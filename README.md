# ScoreBook Android

Aplicativo Android nativo para leitura de partituras em PDF, anotações e organização de setlists.

## Fonte do projeto

O código-fonte da versão 0.2.1 deve ser colocado na raiz deste repositório como `ScoreBook-Android-0.2.1-source.zip`. O arquivo contém a pasta `ScoreBook/` com o projeto Gradle.

Após adicionar o ZIP, o workflow em `.github/workflows/android.yml` extrai a fonte, executa os testes, o lint e compila o APK de depuração.

## Escopo

- Leitura de partituras PDF offline.
- Anotações e exportação de PDF anotado.
- Biblioteca e setlists.
- Pedais Bluetooth compatíveis com teclado HID.
- Sem MIDI USB ou Bluetooth MIDI.

## Estado

A compilação ainda precisa ser confirmada pelo GitHub Actions. Não considere o APK validado até uma execução concluída com sucesso.
