src\Form\Field\Select.php

```
<<<<<<< HEAD
        })
        var isInDataList = data.filter(function(d) {
            return d.id == targetValue;
        }).length > 0;
        if(targetValue && isInDataList ) {
            select2.val(targetValue);
        }
        select2.trigger('change');
=======
        });
        if (target.data('value')) {
            $(target).val(target.data('value'));
        }
        $(target).trigger('change');
>>>>>>> f6919bf491f279f58ae1f346bff4985e0f38ae04
```