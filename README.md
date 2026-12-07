# FIND AI — busca visual web

Aplicação web mobile-first com upload de imagem e integração server-side com Google Cloud Vision Web Detection.

**O que faz:** pesquisa imagens integrais/parciais, imagens visualmente semelhantes e páginas públicas indexadas que contenham correspondências. Mostra os links das fontes.

**O que não faz:** não reconhece rostos para descobrir a identidade de desconhecidos, não encontra contas privadas e não tem acesso irrestrito ao Instagram, Facebook, TikTok ou outras redes.

## Publicação pelo celular (sem computador)

O projeto está preparado para deploy por Docker em um serviço de hospedagem compatível com Render Blueprint.

1. Crie uma conta no GitHub e uma conta no Render pelo navegador do celular.
2. No GitHub, crie um repositório chamado `find-ai` e envie os arquivos deste ZIP (o GitHub mobile/site permite adicionar arquivos pelo navegador; para muitos arquivos, pode ser mais fácil importar o ZIP em um ambiente online como Replit e conectar ao GitHub).
3. No Render, escolha **New > Blueprint** e conecte o repositório `find-ai`.
4. O Render lerá `render.yaml`. Ao solicitar `GOOGLE_CLOUD_API_KEY`, informe a chave criada no Google Cloud. Não coloque a chave no código nem no frontend.
5. Aguarde o deploy e abra a URL HTTPS gerada no iPhone.
6. No Safari, use Compartilhar > Adicionar à Tela de Início para instalar como atalho PWA-like.

A hospedagem `starter` pode ter cobrança. Confira os preços atuais antes de confirmar.

## Credencial necessária para pesquisa real

1. Crie um projeto no Google Cloud Console.
2. Habilite a Cloud Vision API e configure faturamento/limites.
3. Crie uma API key restrita à Cloud Vision API e, se disponível, restrinja-a ao servidor/ambiente de produção.
4. Cadastre a chave como segredo `GOOGLE_CLOUD_API_KEY` no serviço de hospedagem.

Documentação: https://cloud.google.com/vision/docs/detecting-web

## Executar localmente

Requer Python 3.11+ e uma chave do Google Cloud Vision:

```bash
pip install -r requirements.txt
export GOOGLE_CLOUD_API_KEY='SUA_CHAVE'
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

## Endpoints

- `GET /api/health` — estado do serviço e configuração do provedor.
- `POST /api/search` — recebe `image` (multipart) e `consent=true`.
- `GET /privacy` — aviso resumido de privacidade.

## Antes de abrir ao público

- Publique termos e política de privacidade completos, com revisão jurídica LGPD.
- Configure limites de uso, alertas de cobrança e monitoramento.
- Considere Redis/API gateway para rate limiting distribuído.
- Faça teste de segurança e defina canal de atendimento aos titulares.
- Não registre imagens nem dados biométricos em logs.

A imagem é processada em memória pela aplicação e enviada ao Google para executar a busca. Consulte os termos e a política do provedor antes de disponibilizar o serviço ao público.
