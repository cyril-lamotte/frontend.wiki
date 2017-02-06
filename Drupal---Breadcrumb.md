## Fil d'Ariane accessible

> [HTML](https://github.com/cyril-lamotte/frontend/blob/master/boilerplate/templates/breadcrumb.html)


```php
/**
 * Returns HTML for a breadcrumb trail.
 *
 * @param $variables
 *   An associative array containing:
 *   - breadcrumb: An array containing the breadcrumb links.
 */
function pasteur_breadcrumb($variables) {

  $breadcrumb = $variables['breadcrumb'];

  if (!empty($breadcrumb)) {

    // Nav tag width role for RGAAV3
    $output = '<nav role="navigation" class="breadcrumb">';

    // Provide a navigational heading to give context for breadcrumb links to
    // screen-reader users. Make the heading invisible with .visually-hidden.
    $output .= '<div class="breadcrumb-label" id="breadcrumb-label">' . t('You are here') . '</div>';


    $links = '';
    foreach ($breadcrumb as $link) {
      $links .= sprintf('<span>%s</span>', $link);
    }

    // NOTE : Separators are managed directly in CSS width :after / :before pseudo elements

    $output .= '<div aria-labelledby="breadcrumb-label">' . $links . '</div>';
    $output .= '</nav>';
    return $output;
  }
}
```