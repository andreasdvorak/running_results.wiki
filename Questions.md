- Wie kann static/css/style.css aktivert werden?
- Macht es Sinn alle apps beim admin zu registrieren
from django.contrib import admin
# Register your models here.
from .models import events
admin.site.register(Events)
- date     = models.CharField(max_length=10) sollte date sein mit deutscher Syntax