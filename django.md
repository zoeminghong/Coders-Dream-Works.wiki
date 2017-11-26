json格式

返回

```python
from django.core                        
import serializers
@login_required
def ajax_get_data(request):
	json_data = serializers.serialize("json",MyModel.objects.all())
    return HttpResponse(json_data,content_type="application/json")
```

获取

```python
json.loads(request.body)
```

