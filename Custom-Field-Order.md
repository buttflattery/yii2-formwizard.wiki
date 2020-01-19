The field order in the steps works in the following way.

- Checks the `fieldOrder` array if provided the given fields will have the preference in the step according to their order, those not mentioned will be dependent on the order they are retrieved from the model.

- If the `fieldOrder` is not provided then the fields will be ordered according to the order in the `fieldConfig` option.

- If none of the above is used then the default field order in which the fields are retrieved from the model will be used.

You can assign a custom field order for the step using the `fieldOrder` option under the `steps`. 

### Code sample

```php
//View code
use buttflattery\formwizard\FormWizard;
echo FormWizard::widget([
    'formOptions'=>[
        'id'=>'my_form_ajax',
        'enableClientValidation'=>false,
        'enableAjaxValidation'=>true,
    ],
    'steps' => [
        [
            'model' => $shootsModel,
            'title' => 'My Shoots',
            'description' => 'Add your shoots',
            'formInfoText' => 'Fill all fields'
            'fieldOrder'=>['name','description','active']
        ],

    ]
]);
```