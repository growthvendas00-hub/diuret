# Diurie Fit Black

Landing page estática em HTML, CSS e JavaScript. Os arquivos de imagens e fontes estão nas pastas `images/` e `fonts/`.

## Publicar na Vercel

1. Acesse [a importação do repositório na Vercel](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fgrowthvendas00-hub%2Fdiuret).
2. Selecione a conta ou equipe desejada e importe `growthvendas00-hub/diuret`.
3. Mantenha a raiz do projeto em `./` e a branch de produção em `main`.
4. Clique em **Deploy**.

O arquivo `vercel.json` configura o preset **Other**, sem comandos de instalação ou build, e a saída na raiz (`.`). Não são necessárias variáveis de ambiente.

Após conectar o repositório, novos pushes na branch de produção serão publicados pela integração Git da Vercel.

Configuração baseada na [documentação de configuração da Vercel](https://vercel.com/docs/project-configuration/vercel-json).

## Conferir localmente

Na pasta do projeto, com Python instalado:

```sh
python -m http.server 8000
```

Abra `http://localhost:8000`.

Os botões de compra usam links externos de afiliado da Braip. Algumas imagens das opções Maçã Verde e dos kits mistos carregam do domínio `diuriefit.com` e dependem da disponibilidade desse serviço.

`teste-checkout.html` é uma página auxiliar de diagnóstico e fica fora do deploy via `.vercelignore`. O ZIP de backup não é versionado nem publicado.
