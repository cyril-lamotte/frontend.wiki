
## Add links in local tasks menu

```php
/**
 * Implements theme_styleguide_menu_local_tasks_alter().
 */
function jv_styleguide_menu_local_tasks_alter(&$data, $route_name) {

  // Do nothing if user is not logged.
  if (!\Drupal::currentUser()->isAuthenticated()) {
    return;
  }

  $request = \Drupal::request();

  // Add link to manage display on nodes.
  if ($request->attributes->has('node')) {

    $node = $request->attributes->get('node');
    if( $node && is_object( $node ) ) {
      $type = $node->getType();
      $type_label = $node->type->entity->label();

      // Add a tab linking to node/add to all pages.
      $data['tabs'][0]['manage_display'] = array(
        '#theme' => 'menu_local_task',
        '#link' => array(
          'title' => t('Manage display'),
          'url' => Url::fromRoute('entity.entity_view_display.node.default', ['node_type' => $type]),
          'localized_options' => array(
            'attributes' => array(
              'title' => t('Manage the content type display'),
              'class' => ['admin-custom'],
            ),
          ),
        ),
        '#weight' => '200',
      );

      // Add a tab linking to node/add to all pages.
      $data['tabs'][0]['content_list'] = array(
        '#theme' => 'menu_local_task',
        '#link' => array(
          'title' => t("List all '@type'", ['@type' => $type_label]),
          'url' => Url::fromRoute('system.admin_content', ['type' => $type]),
          'localized_options' => array(
            'attributes' => array(
              'class' => ['admin-custom'],
            ),
          ),
        ),
        '#weight' => '201',
      );

    }

  }

}
```