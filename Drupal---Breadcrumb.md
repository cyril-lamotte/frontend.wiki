## Fil d'Ariane accessible

```php
/**
 * Returns HTML for a breadcrumb trail.
 *
 * @param $variables
 *   An associative array containing:
 *   - breadcrumb: An array containing the breadcrumb links.
 */
function mytheme_breadcrumb($variables) {
  $breadcrumb = $variables['breadcrumb'];

  if (!empty($breadcrumb)) {

  	// Nav tag width role for RGAAV3
    $output  = '<nav role="navigation" class="breadcrumb">';

    // Provide a navigational heading to give context for breadcrumb links to
    // screen-reader users. Make the heading invisible with .visually-hidden.
    $output .= '<h2 id="breadcrumb-label">' . t('You are here') . '</h2>';


    $links = '';
    foreach($breadcrumb as $link) {
			$links .= sprintf('<li>%s</li>', $link);
    }

    // NOTE : Separators are managed directly in CSS width :after / :before pseudo elements

    $output .= '<ol aria-labelledby="breadcrumb-label">'. $links .'</ol>';
    $output .= '</nav>';
    return $output;
  }
}
```