While there's no mechanism built in Featherlight gallery to display captions, it's easy to add.

For example, the following code looks for an `<img>` tag within the current target (typically a `<a>` tag), retreives the value of the `alt` attribute and appends a `<div>` with that content.

```
$.featherlightGallery.prototype.afterSlide = function() {
  var title;
  this.$instance.find('.title').remove();
  title = this.$currentTarget.find('img').attr('alt');
  return $('<div class="title">').text(title).appendTo(this.$instance.find('.featherlight-content'));
};
```