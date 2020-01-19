To use a multiple model across steps you can pass the array of models to the `model` option.

```php
use buttflattery\formwizard\FormWizard;
echo FormWizard::widget([
'formOptions' => [
    'id' => 'my_form_multi_model_single_step',
    'options'=>[
        'class'=>'form-inline'
    ],
],
'steps' => [
    [
        'model' => [$shootsModel,$shootTagModel],
        'title' => 'My Shoots',
        'description' => 'Add your shoots',
        'formInfoText' => 'Fill all fields',
    ],
    [
        'model' => $userModel,
        'title' => 'Shoot Tags',
        'description' => 'Add your shoot tags',
        'formInfoText' => 'Fill all fields',
    ],
],
]);
```