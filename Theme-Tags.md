![](https://i.imgur.com/MA4yE8R.png)

```php
echo FormWizard::widget([
    'theme' => FormWizard::THEME_TAGS,
    'steps' => [
        [
            'model' => new Shoots(),
            'title' => 'My Shoots',
            'description' => 'Add your shoots',
            'formInfoText' => 'Fill all fields',
        ],
        [
            'model' => new ShootTag(),
            'title' => 'Shoot Tags',
            'description' => 'Add your shoot tags',
            'formInfoText' => 'Fill all fields'
        ],
    ]
]);
```