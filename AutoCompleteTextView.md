Extends [`carbon.widget.EditText`](https://github.com/ZieIony/Carbon/wiki/EditText).

Adds suport for filtering, external adapter and text completion. This text field doesn't use a popup like `android.widget.AutoCompleteTextView`. Instead you have to provide your own Adapter, which should be connected to a RecyclerView. Sample implementation can be found in Carbon Samples / Demo / Auto Complete.