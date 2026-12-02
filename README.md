# Velvet OEX for Android

Aplicativo OEX que disponibiliza o motor UCI Velvet 8.1.1 para interfaces Android compatíveis, como DroidFish. O identificador do app é `org.velvet.oex`.

## Build

Execute manualmente a action **Build Velvet OEX APK** em GitHub Actions (`workflow_dispatch`). Ela baixa a tag `v8.1.1` do Velvet, compila o binário Rust para `aarch64-linux-android` com NDK API 24, valida as dependências ELF e monta o APK arm64. O APK assinado é publicado como artifact da execução.

Se todos estes secrets estiverem configurados, a action os usa para assinar: `RELEASE_KEYSTORE_BASE64`, `RELEASE_KEYSTORE_PASSWORD`, `RELEASE_KEY_ALIAS` e `RELEASE_KEY_PASSWORD`. Sem o conjunto completo, gera uma chave de debug no runner para a assinatura do APK daquela execução. Essa chave temporária não é adequada para atualizações futuras; configure um keystore permanente para manter o mesmo certificado entre releases.

## Integração OEX

O app inclui o Chess Engine Support Library de Gerhard Kalab no workflow, registra `Velvet 8.1.1` em `enginelist.xml` e fornece `libvelvet.so` para `arm64-v8a`. Instale o APK e selecione o motor na interface de xadrez compatível com OEX.

## Velvet, licença e código-fonte

O motor Velvet foi criado por Matthias Honert. Código-fonte e versão usada neste pacote: [github.com/mhonert/velvet-chess/tree/v8.1.1](https://github.com/mhonert/velvet-chess/tree/v8.1.1). Esta integração compila com `--no-default-features`, portanto desativa o recurso opcional de tablebases Syzygy/Fathom; a busca UCI principal permanece habilitada. O código do motor não foi modificado por este projeto.

Velvet é distribuído sob GNU GPL versão 3 ou posterior. O texto da licença está em [LICENSE](LICENSE). A action e este repositório fornecem os scripts necessários para obter a fonte upstream e reconstruir o APK. Créditos: Matthias Honert (Velvet); Gerhard Kalab (Chess Engine Support Library / OEX).
