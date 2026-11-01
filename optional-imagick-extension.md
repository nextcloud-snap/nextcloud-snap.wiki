# Optional ImageMagick `imagick` extension

Nextcloud's theming app warns when the PHP `imagick` module isn't enabled. It isn't included in the Nextcloud snap on purpose: ImageMagick has a long history of CVEs in its image-parsing code, and the extension runs inside this snap's `php-fpm` (with this snap's privileges), so it is opt-in.

To enable ImageMagick install the companion **imagick** snap (https://snapcraft.io/imagick) and connect the plug. The companion ships `imagick.so` plus a self-built, full-featured ImageMagick 7 behind a `content` interface. 

Install imagick snap and connect the plug:

    sudo snap install imagick
    sudo snap connect nextcloud:imagick imagick:php-extensions

`php-fpm` is restarted automatically on connect (and on disconnect), so PHP
picks up the module on the next request. When the imagick snap refreshes
(for example, to an ImageMagick security release), `php-fpm` notices within
a minute and reloads gracefully to load the new version. The admin overview
(Settings -> Overview) should no longer show the imagick warning. To check
from the command line:

    sudo nextcloud.occ setupchecks

The provided ImageMagick covers what Nextcloud uses it for: SVG (theming
favicons), HEIC/HEIF, TIFF/TGA/SGI/Photoshop, PDF/PostScript/Illustrator (via
ghostscript), font previews, plus png/jpeg/webp/gif. Note that Nextcloud keeps
most of those previews disabled until you list them in the `enabledPreviewProviders`
config value.

example config.php array

```
  'enabledPreviewProviders' =>
  array (
    0 => 'OC\\Preview\\SVG',
    1 => 'OC\\Preview\\TIFF',
    2 => 'OC\\Preview\\PDF',
    3 => 'OC\\Preview\\Illustrator',
    4 => 'OC\\Preview\\Postscript',
    5 => 'OC\\Preview\\Font',
    6 => 'OC\\Preview\\HEIC',
    7 => 'OC\\Preview\\TGA',
    8 => 'OC\\Preview\\SGI',
  ),
```

To stop using it:

    sudo snap disconnect nextcloud:imagick

or remove the imagick snap. 

    sudo snap remove imagick

Disconnecting or removing it stops the exposure from that point on; it does not undo anything that happened while the plug was
connected.

## Adding Nextcloud Preview Providers

Nextcloud Preview Providers that can be added to the enabledPreviewProviders array in the config/config.php file. See [Nextcloud documentation](https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/config_sample_php_parameters.html#previews) and 
see [community support](https://help.nextcloud.com/t/preview-settings-not-described-well/197952)

### No External Dependencies

These providers can be enabled without any additional software dependencies.

    OC\Preview\PNG
    OC\Preview\JPEG
    OC\Preview\GIF
    OC\Preview\BMP
    OC\Preview\XBitmap
    OC\Preview\MarkDown
    OC\Preview\MP3
    OC\Preview\TXT
    OC\Preview\Krita

### ImageMagick Dependency

These providers require the ImageMagick extension to be installed and enabled.

    OC\Preview\SVG
    OC\Preview\TIFF
    OC\Preview\PDF
    OC\Preview\Illustrator
    OC\Preview\Photoshop
    OC\Preview\Postscript
    OC\Preview\Font
    OC\Preview\HEIC
    OC\Preview\TGA
    OC\Preview\SGI

