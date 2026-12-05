# Cafeína

Um utilitário para o Windows não hibernar enquanto um trabalho longo roda, com uma pesquisa
opcional de biometria comportamental embutida. Fica na bandeja, funciona sem instalação e sem
permissão de administrador.

Este repositório existe só para **distribuir as versões**. O código não está aqui.

*A utility that keeps Windows awake while a long job runs, with an opt-in behavioural biometrics
study built in. Lives in the tray, runs without installation and without administrator rights.
This repository exists only to distribute releases; the source is not here.*

---

## Baixar · Download

A versão atual está em **[Releases](../../releases/latest)**.

*The current version is under **[Releases](../../releases/latest)**.*

## Confira o arquivo antes de executar · Verify before running

Cada versão publica o SHA-256 do arquivo. Vale conferir: é a única forma de saber que o que você
baixou é o que foi publicado.

*Every release publishes the file's SHA-256. Checking it is worth the ten seconds: it is the only
way to know that what you downloaded is what was published.*

```powershell
Get-FileHash Cafeina-<versao>.exe -Algorithm SHA256
```

Compare o resultado com o valor na página da versão. Se não bater, não execute.

*Compare the result with the value on the release page. If it does not match, do not run it.*

## O que ele coleta · What it collects

Nada, até você ligar. A coleta é opt-in, cada envio exige consentimento explícito, e você pode
revogar e apagar o que enviou a qualquer momento.

O **texto que você digita nunca é armazenado**. O que é medido são tempos: quanto uma tecla fica
pressionada e os intervalos entre teclas. Senhas não são medidas: enquanto a tela de bloqueio, um
prompt do UAC, um diálogo de credencial ou um gerenciador de senhas estiver em foco, tudo é
descartado antes de ser contado.

*Nothing, until you turn it on. Collection is opt-in, every upload needs explicit consent, and you
can revoke and delete what you sent at any time. **The text you type is never stored**: what is
measured is timing, how long a key is held and the intervals between keys. Passwords are not
measured, because input is discarded while a lock screen, a UAC prompt, a credential dialog or a
password manager holds focus.*

A descrição completa, item por item, está em
**[cafeina.lucas.mat.br/coleta](https://cafeina.lucas.mat.br/coleta)**.

*The full, item-by-item description is at
**[cafeina.lucas.mat.br/coleta](https://cafeina.lucas.mat.br/coleta)**.*

## A pesquisa · The research

Os primeiros resultados, com método e dados, estão publicados em
[Cafeína: resultados iniciais](https://lucas.mat.br/blog/cafeina-ritmo-de-digitacao/)
([English](https://lucas.mat.br/en/blog/cafeina-typing-rhythm/)).

## Participar · Taking part

Quem quiser contribuir com dados precisa de uma chave de autorização. Fale comigo pelo
[LinkedIn](https://www.linkedin.com/in/lucasvitti/).

*Contributing data needs an authorisation key. Reach me on
[LinkedIn](https://www.linkedin.com/in/lucasvitti/).*
