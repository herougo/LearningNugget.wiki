1) Instead of _orderService.SubmitOrder calling _paymentService.Charge, and _paymentService.Charge calling _orderService.MarkAsPaid, create a higher level CheckoutOrchestrator class.

```C#
public class CheckoutOrchestrator
{
    private readonly IOrderService _orderService;
    private readonly IPaymentService _paymentService;

    public async Task CheckoutAsync(Order order)
    {
        var orderId = await _orderService.Submit(order);
        var result = await _paymentService.Charge(orderId, order.TotalAmount);

        if (result.Success)
            await _orderService.MarkAsPaid(orderId);
        else
            await _orderService.MarkAsFailed(orderId);
    }
}
```

2. Refactoring classes with too many constructor dependencies: https://blog.ploeh.dk/2010/02/02/RefactoringtoAggregateServices/
Cluster grouped dependencies into another class and use that as a dependency instead.

3. Decoupling Redux from your React code with hooks: https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Code-Review-11-useMemo-For-Object-Returns-in-Hooks .
