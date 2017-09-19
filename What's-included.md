## What's included

This project includes quite a bit, so make sure you're familiar with the toolset before you start writing SCSS to accompany it, or you might end up reinventing the wheel.

#### Palettes
There's a fancy color palette to save having to think up too many variable names, or try and remember what they all are.

`color: @include(palette(grey));` calls in the base grey, which happens to be the YC grey brand color.

`color: @include(palette(grey, tertiary));` calls in the teritary grey color.

#### EM and rem
I prefer to use REM (and sometimes em). If you know the PX value, great! If not you can use `@include rem(16px);` to generate `1rem`.

#### Mobile First
Stylesheets are built mobile first. 80% of internet traffic used their mobile in 2016, this could jump to 93% in 2017.

When you need to make something look different on desktop you can do the following.

```
.my-class {
  color: pink

  @include breakpoint(md) {
    color: green
  }
}
```

You can see the list of breakpoint variables in the variables file from xxs to lg.

## BEM
I also use BEM. Harry Roberts has the best explanation for this I've ever read. [link here](https://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)

And if you have spare second, read [this](http://csswizardry.com/2012/11/code-smells-in-css/) on bad css.