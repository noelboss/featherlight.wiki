By default, featherlight will resize images to fit horizontally and truncate to fit vertically.

To resize in both directions is challenging.

Currently, you need to use the `next` branch and inspire yourself from this code:

    # This is coffeescript, translate with http://js2coffee.org/
    # uses naturalWidth & Heigth from http://www.jacklmoore.com/notes/naturalwidth-and-naturalheight-in-ie/

    resizeImage = ($img, $container) ->
      [contW, contH] = (parseInt($container.css(dim),10) for dim in ['width', 'height'])
      [imgW,  imgH] = ($img[dim]() for dim in ['naturalWidth', 'naturalHeight'])
      maxRatio = Math.max(imgW / contW, imgH / contH, 1);
      $img.css('width', "#{imgW / maxRatio}px")

    $.featherlightGallery.defaults.gallery.afterImage = ->
      $img = @$instance.find('img').css('width', '100%') # Reset css first so container can grow
      resizeImage($img, @$instance.find('.featherlight-content'))

    $.featherlight.defaults.afterOpen = ->
      resizeImage(@$instance.find('img'), @$instance.find('.featherlight-content'))
