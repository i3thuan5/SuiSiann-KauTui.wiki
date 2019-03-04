```
from SuiSiannAdminApp.models import 句表
for ku in 句表.objects.order_by('-id'):
    print(ku.id)
    ku.重對齊()
```