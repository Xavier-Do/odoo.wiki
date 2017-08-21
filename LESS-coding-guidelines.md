# Generic rules

* Order properties following the position - flex - display - size - margin - padding - border - background - font order:
```less
    .o_my_class {
        position: relative;
        .o-flex(1, 1, auto);
        display: block;
        width: 200px;
        height: 150px;
        margin: 10px 25px;
        padding: 8px;
        border: 3px solid red;
        background: blue;
        font-size: 2px;
        // ...
    }
```