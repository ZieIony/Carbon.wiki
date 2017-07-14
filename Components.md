Components are simple building blocks based on Data Binding. Components provide the most accurate, complete layouts of rows, cells, dividers and headers described in Material Design guidelines. Each layout has a corresponding item interface and a default item implementation. In addition to components and items there are adapters, which provide convenient way of preparing complex, RecyclerView-based lists.

The following code can be used to create a registration form using components and a RecyclerView.

```Java
RecyclerView recycler = findViewById(R.id.recycler);
recycler.setLayoutManager(new LinearLayoutManager(this));

RowListAdapter<Serializable> adapter = new RowListAdapter<>(DefaultIconEditTextItem.class, IconEditTextRow::new);
adapter.addFactory(PaddingItem.class, PaddingRow::new);
adapter.addFactory(String.class, parent -> new DataBindingComponent<>(parent, R.layout.row_description));
adapter.addFactory(DividerItem.class, DividerRow::new);
adapter.addFactory(DefaultIconPasswordItem.class, IconPasswordRow::new);
adapter.addFactory(DefaultIconDropDownItem.class, IconDropDownRow::new);
recycler.setAdapter(adapter);

adapter.setItems(Arrays.asList(
        new PaddingItem(getResources().getDimensionPixelSize(R.dimen.carbon_paddingHalf)),
        "Forms such as registration screen can be easily created with reusable components and a recycler",
        new DefaultIconEditTextItem(new VectorDrawable(getResources(), R.raw.profile), "login", ""),
        new DefaultIconEditTextItem(new VectorDrawable(getResources(), R.raw.email), "email", ""),
        new DefaultIconPasswordItem(new VectorDrawable(getResources(), R.raw.lock), "password", ""),
        new DefaultIconPasswordItem(null, "retype password", ""),
        new DefaultIconDropDownItem<>(new VectorDrawable(getResources(), R.raw.gender), "sex", new String[]{"Male", "Female"}, "Male"),
        new PaddingItem(getResources().getDimensionPixelSize(R.dimen.carbon_paddingHalf))));
```

### Components

* [AvatarTextRatingSubtextDateRow](https://github.com/ZieIony/Carbon/wiki/AvatarTextRatingSubtextDateRow)
* [AvatarTextRow](https://github.com/ZieIony/Carbon/wiki/AvatarTextRow)
* [AvatarTextSubtext2DateRow](https://github.com/ZieIony/Carbon/wiki/AvatarTextSubtext2DateRow)
* [AvatarTextSubtextDateRow](https://github.com/ZieIony/Carbon/wiki/AvatarTextSubtextDateRow)
* [CheckBoxRow](https://github.com/ZieIony/Carbon/wiki/CheckBoxRow)
* [DividerRow](https://github.com/ZieIony/Carbon/wiki/DividerRow)
* [HeaderRow](https://github.com/ZieIony/Carbon/wiki/HeaderRow)
* [IconDropDownRow](https://github.com/ZieIony/Carbon/wiki/IconDropDownRow)
* [IconEditTextRow](https://github.com/ZieIony/Carbon/wiki/IconEditTextRow)
* [IconPasswordRow](https://github.com/ZieIony/Carbon/wiki/IconPasswordRow)
* [IconSearchRow](https://github.com/ZieIony/Carbon/wiki/IconSearchRow)
* [IconTextRow](https://github.com/ZieIony/Carbon/wiki/IconTextRow)
* [ImageTextSubtextDateRow](https://github.com/ZieIony/Carbon/wiki/ImageTextSubtextDateRow)
* [PaddedDividerRow](https://github.com/ZieIony/Carbon/wiki/PaddedDividerRow)
* [PaddedHeaderRow](https://github.com/ZieIony/Carbon/wiki/PaddedHeaderRow)
* [PaddingRow](https://github.com/ZieIony/Carbon/wiki/PaddingRow)
