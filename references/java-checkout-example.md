# Java Checkout Example: Minimal SOLID Refactor

Use this example when a service mixes a growing policy conditional with persistence and external side effects. It demonstrates the boundary decisions; adapt naming and packaging to the repository.

## Scenario

`CheckoutService` currently:

- calculates `NONE` and `VIP` discounts in an `if/else`;
- constructs a MySQL DAO;
- calls static PDF and SMTP utilities;
- must retain `checkout(Order, String)`;
- has confirmed `THRESHOLD` and `FLASH` discounts plus a second invoice format;
- has only speculative database migration and SMS requirements.

The smallest justified seams are discount policy, order storage, and invoice issuing. A notifier port is justified by the existing SMTP side-effect boundary and isolated failure tests, but SMS is not implemented.

## Package Shape

```text
checkout/domain/          Order, Receipt, DiscountPolicy
checkout/application/     CheckoutService, OrderRepository, InvoiceIssuer, PaymentNotifier
checkout/infrastructure/  MySqlOrderRepository, PdfInvoiceIssuer, EmailPaymentNotifier
checkout/bootstrap/       CheckoutCompositionRoot
```

Source dependencies point inward:

```text
bootstrap -> application + infrastructure
infrastructure -> application/domain
application -> domain
domain -> nothing external
```

## Stable Policy and Client-Owned Ports

```java
// checkout/domain/Order.java
package checkout.domain;

import java.math.BigDecimal;

public record Order(String id, String customerEmail, BigDecimal subtotal) {
    public Order {
        if (id == null || customerEmail == null || subtotal == null) {
            throw new IllegalArgumentException("order fields are required");
        }
        if (subtotal.signum() < 0) {
            throw new IllegalArgumentException("subtotal must be non-negative");
        }
    }
}
```

```java
// checkout/domain/Receipt.java
package checkout.domain;

import java.math.BigDecimal;

public record Receipt(BigDecimal total) {}
```

```java
// checkout/domain/DiscountPolicy.java
package checkout.domain;

import java.math.BigDecimal;

public interface DiscountPolicy {
    String code();
    BigDecimal apply(Order order);
}
```

```java
// checkout/domain/DiscountCalculator.java
package checkout.domain;

import java.math.BigDecimal;
import java.util.Collection;
import java.util.Map;
import java.util.function.Function;
import java.util.stream.Collectors;

public final class DiscountCalculator {
    private final Map<String, DiscountPolicy> policies;

    public DiscountCalculator(Collection<DiscountPolicy> policies) {
        this.policies = policies.stream().collect(Collectors.toUnmodifiableMap(
            DiscountPolicy::code,
            Function.identity(),
            (left, right) -> {
                throw new IllegalArgumentException("duplicate discount: " + left.code());
            }
        ));
    }

    public BigDecimal calculate(Order order, String code) {
        DiscountPolicy policy = policies.get(code);
        if (policy == null) {
            throw new IllegalArgumentException("unknown discount: " + code);
        }
        return policy.apply(order);
    }
}
```

```java
// checkout/domain/NoneDiscount.java
package checkout.domain;

import java.math.BigDecimal;

public final class NoneDiscount implements DiscountPolicy {
    public String code() { return "NONE"; }
    public BigDecimal apply(Order order) { return order.subtotal(); }
}
```

```java
// checkout/domain/VipDiscount.java
package checkout.domain;

import java.math.BigDecimal;
import java.math.RoundingMode;

public final class VipDiscount implements DiscountPolicy {
    private static final BigDecimal RATE = new BigDecimal("0.80");

    public String code() { return "VIP"; }

    public BigDecimal apply(Order order) {
        return order.subtotal().multiply(RATE).setScale(2, RoundingMode.HALF_UP);
    }
}
```

The policy interface is justified by confirmed new discount algorithms. `FLASH` should receive a `Clock`; do not call the system clock directly inside policy.

```java
// checkout/application/OrderRepository.java
package checkout.application;

import checkout.domain.Order;
import java.math.BigDecimal;

public interface OrderRepository {
    void save(Order order, BigDecimal total);
}
```

```java
// checkout/application/InvoiceIssuer.java
package checkout.application;

import checkout.domain.Order;
import java.math.BigDecimal;

public interface InvoiceIssuer {
    void issue(Order order, BigDecimal total);
}
```

```java
// checkout/application/PaymentNotifier.java
package checkout.application;

import checkout.domain.Order;
import java.math.BigDecimal;

public interface PaymentNotifier {
    void paid(Order order, BigDecimal total);
}
```

```java
// checkout/application/CheckoutService.java
package checkout.application;

import checkout.domain.DiscountCalculator;
import checkout.domain.Order;
import checkout.domain.Receipt;

public final class CheckoutService {
    private final DiscountCalculator discounts;
    private final OrderRepository orders;
    private final InvoiceIssuer invoices;
    private final PaymentNotifier notifier;

    public CheckoutService(
            DiscountCalculator discounts,
            OrderRepository orders,
            InvoiceIssuer invoices,
            PaymentNotifier notifier) {
        this.discounts = discounts;
        this.orders = orders;
        this.invoices = invoices;
        this.notifier = notifier;
    }

    public Receipt checkout(Order order, String discountType) {
        var total = discounts.calculate(order, discountType);
        orders.save(order, total);
        invoices.issue(order, total);
        notifier.paid(order, total);
        return new Receipt(total);
    }
}
```

`CheckoutService` contains orchestration policy. It does not import MySQL, PDF, SMTP, framework, or vendor types.

## Concrete Adapters

Adapters implement application-owned ports. Their internal vendor code is intentionally abbreviated because it is not part of the boundary decision.

```java
// checkout/infrastructure/MySqlOrderRepository.java
package checkout.infrastructure;

import checkout.application.OrderRepository;
import checkout.domain.Order;
import java.math.BigDecimal;
import javax.sql.DataSource;

public final class MySqlOrderRepository implements OrderRepository {
    private final DataSource dataSource;

    public MySqlOrderRepository(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void save(Order order, BigDecimal total) {
        // Execute a parameterized insert/update using dataSource.
    }
}
```

```java
// checkout/infrastructure/PdfInvoiceIssuer.java
package checkout.infrastructure;

import checkout.application.InvoiceIssuer;
import checkout.domain.Order;
import java.math.BigDecimal;

public final class PdfInvoiceIssuer implements InvoiceIssuer {
    public void issue(Order order, BigDecimal total) {
        // Delegate to the PDF library here.
    }
}
```

```java
// checkout/infrastructure/MailClient.java
package checkout.infrastructure;

public interface MailClient {
    void send(String recipient, String message);
}
```

```java
// checkout/infrastructure/EmailPaymentNotifier.java
package checkout.infrastructure;

import checkout.application.PaymentNotifier;
import checkout.domain.Order;
import java.math.BigDecimal;

public final class EmailPaymentNotifier implements PaymentNotifier {
    private final MailClient mail;

    public EmailPaymentNotifier(MailClient mail) {
        this.mail = mail;
    }

    public void paid(Order order, BigDecimal total) {
        mail.send(order.customerEmail(), "paid: " + total);
    }
}
```

## Composition Root

Concrete construction belongs outside `CheckoutService`:

```java
// checkout/bootstrap/CheckoutCompositionRoot.java
package checkout.bootstrap;

import checkout.application.CheckoutService;
import checkout.domain.DiscountCalculator;
import checkout.domain.NoneDiscount;
import checkout.domain.VipDiscount;
import checkout.infrastructure.EmailPaymentNotifier;
import checkout.infrastructure.MailClient;
import checkout.infrastructure.MySqlOrderRepository;
import checkout.infrastructure.PdfInvoiceIssuer;
import java.util.List;
import javax.sql.DataSource;

public final class CheckoutCompositionRoot {
    private CheckoutCompositionRoot() {}

    public static CheckoutService create(DataSource dataSource, MailClient mail) {
        return new CheckoutService(
            new DiscountCalculator(List.of(new NoneDiscount(), new VipDiscount())),
            new MySqlOrderRepository(dataSource),
            new PdfInvoiceIssuer(),
            new EmailPaymentNotifier(mail)
        );
    }
}
```

If legacy callers require `new CheckoutService()`, preserve compatibility in an outer legacy facade or migration adapter. Do not put concrete default wiring back inside the application service.

## Tests That Prove the Design

### Characterization

- `NONE` and `VIP` totals, rounding, null/unknown codes, and existing error messages.
- Side-effect order: save, invoice, notify.
- Existing partial-failure behavior until transaction/idempotency requirements are explicitly changed.

### Contract and unit tests

- Run the same `DiscountPolicy` contract against every policy: non-negative totals, declared rounding, and supported order boundaries.
- Register a test `THRESHOLD` policy without modifying `DiscountCalculator` or `CheckoutService`.
- Use recording fakes for the three application ports and assert one call with the same order and total.
- Assert that calculation failure invokes no port.

### Integration tests

- Verify `MySqlOrderRepository` against a real/test-container schema.
- Verify PDF output structure independently.
- Verify mail adapter mapping and failure translation independently.

### Architecture test

Enforce that `checkout.domain` and `checkout.application` do not depend on `checkout.infrastructure` or `checkout.bootstrap`. Tools such as ArchUnit can automate this in Java projects.

## Intentionally Deferred

- SMS, because it is speculative.
- A DI framework, because manual construction is small.
- Database migration logic, because the current port already isolates the boundary.
- Transaction/outbox/idempotency redesign, because it changes business failure semantics.
- A universal plugin system, because only discount and invoice variation are evidenced.

The result is SOLID because demonstrated changes are localized and dependency direction is controlled—not because it contains many types.
