# Native modal dialog

Use a labeled native `dialog` and open it with `showModal()`. Put content in `dialog-body`. The open helper takes a dialog ID. The close helper finds the dialog containing the button. The browser handles Escape, focus containment, and focus restoration.

```html
<button id="open-delivery-dialog" type="button" class="btn btn-default"
        onclick="openDialog('delivery-dialog')">View delivery information</button>

<dialog id="delivery-dialog" aria-labelledby="delivery-dialog-title">
  <div class="dialog-body">
    <h2 id="delivery-dialog-title" class="text-xl mb-2">Delivery information</h2>
    <p>Orders are prepared after you confirm your delivery address.</p>
    <div class="d-flex justify-content-end mt-4">
      <button type="button" class="btn btn-primary" onclick="closeDialog(this)" autofocus>Close</button>
    </div>
  </div>
</dialog>
```

```javascript
function openDialog(id) {
  document.getElementById(id).showModal();
}

function closeDialog(button) {
  button.closest("dialog").close();
}
```
