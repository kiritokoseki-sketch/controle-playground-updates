# Controle Playground — atualizações

Repo público só de distribuição do APK. O app lê `update.json` daqui,
compara com a versão instalada e, se houver versão nova, mostra o
aviso dentro do app, baixa o APK do asset da GitHub Release, confere
o SHA-256, o pacote, o versionCode e a assinatura, e abre o
instalador do Android. Nada de baixar APK manualmente.

Como a release nasce: o APK da versão fica versionado em base64,
em partes, em `releases/v<versão>/` junto do `update.json`; o workflow
`.github/workflows/release.yml` decodifica, confere o SHA-256 contra
o manifesto e cria/atualiza a GitHub Release `v<versão>` com o APK
como asset. Aqui só moram `update.json`, este README, o workflow, os
APKs em base64 e as releases. Nenhum código de acesso, segredo,
keystore ou dado pessoal.
