Planned Actions
1. Update `vue2` to current
2. Add dependency for `vue-next`

Discussion Items
1. How can we illustrate the combination of `R` + `vue` +(maybe) `Shiny`?
1. What experiments would help us understand the ways we can ease the integration of `R` + `vue` and discover popular use cases?
1. What components and frameworks would we like to target?
1. Does `vue-next` give us anything specific that `vue2` does not from the perspective of an `R` user?
1. Can we use `vue-next` reactivity as a replacement for `Shiny.shinyapp.$inputValues`? [issue](https://github.com/vue-r/vueR/issues/6)
1. Can we shift some control to vuex for ui/frontend state?  [issue](https://github.com/vue-r/vueR/issues/7)
1. How can we integrate router?
1. How should we leverage the new abilities in `packer`?
1. Can vue bring more interactivity to `rmarkdown`?
1. Could `props` lead to a simpler version of crosstalk (underused as too intricate)?

Thoughts
1. vue can potentially make [custom shiny outputs](https://shiny.rstudio.com/articles/building-outputs.html) relevant; currently underused (perhaps htmlwidgets are easier)? [issue](https://github.com/vue-r/vueR/issues/8)