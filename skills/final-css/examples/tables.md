# Responsive data table

Wrap the table in `table-responsive` so horizontal scrolling stays inside the wrapper. Give the scroll region a keyboard focus stop and a label. Use a caption, column headers with `scope="col"`, and row headers with `scope="row"` when each row has a natural identifier.

```html
<div class="table-responsive" role="region" aria-labelledby="orders-caption" tabindex="0">
  <table class="table table-hover">
    <caption id="orders-caption" class="text-left font-semibold pb-2">Recent orders</caption>
    <thead>
      <tr>
        <th scope="col">Order</th>
        <th scope="col">Customer</th>
        <th scope="col">Status</th>
        <th scope="col" class="text-right">Total</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">#1042</th>
        <td>Avery Chen</td>
        <td>Ready for pickup</td>
        <td class="text-right">$24.00</td>
      </tr>
      <tr>
        <th scope="row">#1041</th>
        <td>Jordan Lee</td>
        <td>Delivered</td>
        <td class="text-right">$38.00</td>
      </tr>
    </tbody>
  </table>
</div>
```

Keep real headers in the table at every viewport width. When adding columns, check that the scroll wrapper still fits within its grid or flex parent.
