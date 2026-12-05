---
title: "Lição 12 - Implantar o site com GitHub Pages"
description: "Use o aplicativo GitHub Copilot para configurar um fluxo de trabalho do Pages, revisar a solicitação pull e verificar o Space Quiz publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Dê ao Space Quiz uma presença pública implantando-o com o GitHub Pages. O Copilot pode preparar o fluxo de trabalho e orientar a implantação, mas você continua responsável por revisar as alterações e confirmar que o site está ativo.

Nesta lição, você vai:

- pedir ao Copilot que configure uma implantação do GitHub Pages.
- revisar o fluxo de trabalho e a solicitação pull antes de mesclar.
- acompanhar a implantação e verificar o site publicado.

## Cenário

O Space Quiz já está em um repositório do GitHub, mas as pessoas ainda precisam de uma maneira simples de experimentá-lo. Publicar o site de arquivo único com o GitHub Pages disponibiliza-o em uma URL pública, sem adicionar um servidor ou uma dependência de tempo de execução.

## Peça ao Copilot que prepare a implantação

> [!WARNING]
> Criar uma solicitação pull pode confirmar e enviar código. Revise suas configurações de aprovação e o repositório de destino antes de enviar este prompt. Com **Aprovar tudo**, não espere um prompt de confirmação separado.

Na sessão do aplicativo Copilot para `space-quiz`, envie este prompt:

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## Revise o fluxo de trabalho e a solicitação pull

1. Confirme que o README foi adicionado somente se o repositório ainda não tiver um.
2. Revise as alterações da solicitação pull, incluindo as etapas de build e implantação do fluxo de trabalho, os gatilhos e as permissões.
3. Confirme que o fluxo de trabalho implante a partir do branch padrão, não de uma solicitação pull não mesclada.
4. Solicite as correções necessárias e revise a comparação atualizada. Aguarde a aprovação das verificações obrigatórias da solicitação pull antes de autorizar a mesclagem.

## Autorize a mesclagem e a implantação

> [!WARNING]
> O prompt a seguir autoriza o agente a mesclar a solicitação pull revisada, alterar as configurações do Pages do repositório e publicar o site. Envie-o somente depois de concluir a revisão e confirmar o repositório e a solicitação pull. As configurações de aprovação podem permitir essas ações sem outro prompt de confirmação.

Substitua `<PR_NUMBER>` pelo número da solicitação pull que você revisou e envie este prompt separado:

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![Diagrama de três etapas: uma solicitação pull do space-quiz mesclada; uma execução bem-sucedida de Deploy website no GitHub Actions com os passos Build website, Upload artifact e Deploy to Pages; e o Space Quiz publicado em yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Verifique a implantação

1. Acompanhe a execução de implantação do GitHub Actions até que seja concluída com sucesso.
2. Abra a URL informada e confirme que o Space Quiz é carregado.

Se o agente não puder habilitar o Pages ou mesclar a solicitação pull, siga as instruções específicas fornecidas. Não considere a tarefa concluída até que a implantação seja bem-sucedida e o site ativo seja carregado.

## Resumo e próximos passos

Seu Space Quiz agora está disponível como um site ativo, e você verificou a implantação em vez de confiar apenas no relatório do agente. Continue para a [Lição 13: Revisão e próximos passos][proxima-licao].

[proxima-licao]: ../13-review/
