Aqui entra um tutorial de como rodar local, criar páginas para teste, como escrevre no Django (Markdown) etc

## Como criar um novo modelo de página

1. Criar uma classe na definição de páginas modelo [neste .py](https://github.com/basedosdados/website/blob/master/django/apps/pages/models.py)

Só é definido nesse passo os tipos de elementos que vão ser usados na página, sem layout ou outros detalhes (isso será feito no Next).

2. Adicionar um novo layout no Next (em desenvolvimento) [aqui](https://github.com/basedosdados/website/blob/master/next/pages/blog/%5BpageId%5D.js)