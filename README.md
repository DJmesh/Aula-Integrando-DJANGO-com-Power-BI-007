# 📊 Aula 7 - Integração Django + API Pública + Power BI (Consulta em Branco)

## 🚀 Objetivo da Aula
Nesta aula, vamos criar um **pipeline de dados completo** que consome informações de uma **API pública** em intervalos definidos, armazena os dados em um **servidor Django** e os disponibiliza via endpoints para consumo no **Power BI**, utilizando **Consultas em Branco** ao invés de conexão web tradicional.

---

## 🏗️ Arquitetura do Projeto

```mermaid
graph TD
    A[API Pública] -->|requests agendados| B[Django Backend]
    B -->|endpoints REST| C[Power BI Consulta em Branco]
    C -->|dashboards dinâmicos| D[Usuários/Stakeholders]
```

- **API Pública** → Fonte de dados (ex.: clima, posts, etc.).  
- **Django Backend** → Responsável por consumir, armazenar e expor os dados.  
- **Banco de Dados** → Guarda histórico em **ordem decrescente** para facilitar relatórios.  
- **Power BI** → Conecta via **Consulta em Branco (M)** e exibe dashboards sempre atualizados.  

---

## ⚙️ Estrutura de Pastas do Django

```bash
projeto_aula7/
│── manage.py
│── requirements.txt
│── app_core/
│   ├── models.py
│   ├── views.py
│   ├── serializers.py
│   ├── urls.py
│   ├── tasks.py   # Agendamento e coleta de dados da API
│── projeto_aula7/
│   ├── settings.py
│   ├── urls.py
```

---

## 📥 Passo 1 - Consumindo API Pública

Exemplo com **JSONPlaceholder** (posts):

```python
# app_core/tasks.py
import requests
from django.utils import timezone
from .models import Post

def fetch_posts():
    url = "https://jsonplaceholder.typicode.com/posts"
    response = requests.get(url)
    data = response.json()

    for item in data:
        Post.objects.create(
            external_id=item["id"],
            title=item["title"],
            body=item["body"],
            created_at=timezone.now()
        )
```

---

## 🗂️ Passo 2 - Model Django

```python
# app_core/models.py
from django.db import models

class Post(models.Model):
    external_id = models.IntegerField(unique=True)
    title = models.CharField(max_length=200)
    body = models.TextField()
    created_at = models.DateTimeField()

    class Meta:
        ordering = ["-created_at"]  # sempre decrescente
```

---

## 🌐 Passo 3 - Endpoint no Django

```python
# app_core/views.py
from rest_framework.viewsets import ReadOnlyModelViewSet
from .models import Post
from .serializers import PostSerializer

class PostViewSet(ReadOnlyModelViewSet):
    queryset = Post.objects.all()
    serializer_class = PostSerializer
```

```python
# app_core/serializers.py
from rest_framework import serializers
from .models import Post

class PostSerializer(serializers.ModelSerializer):
    class Meta:
        model = Post
        fields = "__all__"
```

```python
# app_core/urls.py
from rest_framework.routers import DefaultRouter
from .views import PostViewSet

router = DefaultRouter()
router.register(r'posts', PostViewSet, basename='posts')
urlpatterns = router.urls
```

---

## ⏰ Passo 4 - Agendamento Automático

Usando **django-crontab**:

```bash
pip install django-crontab
```

```python
# settings.py
INSTALLED_APPS += ["django_crontab"]

CRONJOBS = [
    ('*/15 * * * *', 'app_core.tasks.fetch_posts')  # a cada 15 min
]
```

Rodar o cron:

```bash
python manage.py crontab add
python manage.py crontab show
```

---

## 🔗 Passo 5 - Conectando no Power BI via Consulta em Branco

1. Abra o **Power BI Desktop**.  
2. Vá em **Obter Dados > Consulta em Branco**.  
3. No editor avançado cole o código M:

```m
let
    Fonte = Json.Document(Web.Contents("http://localhost:8000/api/posts/")),
    Dados = Table.FromList(Fonte, Record.ToTable, {"Key", "Value"})
in
    Dados
```

⚠️ Substitua `http://localhost:8000/api/posts/` pelo seu endpoint Django.  

---

## 🔄 Atualização Automática no Power BI

- Configure o **intervalo de atualização** no serviço Power BI.  
- Como os dados são salvos em ordem **decrescente**, sempre aparecerão os registros mais recentes no topo.  

---

## 📊 Dashboard no Power BI

📌 Exemplos de visuais possíveis:
- Tabela com últimos registros.  
- Gráfico de linha (posts ao longo do tempo).  
- Cartão com último post.  

👉 *(insira aqui prints do seu dashboard)*  

---

## 🖼️ Espaço para Imagens

- **Print 1**: Estrutura Django rodando.  
- **Print 2**: Editor de Consultas em Branco no Power BI.  
- **Print 3**: Dashboard final publicado.  

---

## ✅ Conclusão

Nesta aula, você aprendeu a:
- Criar pipeline Django + API Pública.  
- Armazenar dados em ordem decrescente.  
- Expor endpoints REST para o Power BI.  
- Conectar via **Consulta em Branco**.  
- Configurar agendamentos automáticos de coleta e atualização.  

🔗 Agora você possui um fluxo de **ETL completo** com **Django + Power BI**!
