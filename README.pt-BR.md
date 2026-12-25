# Cronista de Memórias com Pets · ARA 4198

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4198/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4198/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Memórias com Pets logo">

**Cronista de memórias com pets com linha do tempo, fotos descritas, marcos e retrospectiva.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Cronista de memórias com pets com linha do tempo, fotos descritas, marcos e retrospectiva. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Date cada registro e descreva as fotos em palavras: o você do futuro agradece o contexto, não só a imagem.
- Suas fotos e histórias ficam neste aparelho: exporte um backup local sob seu controle e só compartilhe memórias publicamente quando quiser de verdade.
- Progresso é informação, não pressão: uma semana mais lenta é dado para o plano, nunca falha de cuidado.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seu pet ou você é enviado a lugar nenhum.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:41980> — inglês padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Registros planejados na linha do tempo** = `30.0`
- **Registros escritos** = `12.0`
- **Registros por semana** = `3.0`
- **Semanas para cobrir** = `7.0`

Saídas:

- **Registros restantes**: `18.0`
- **Necessário por semana**: `2.57`
- **Projeção de registros**: `30.0`
- **Escrito até aqui (%)**: `40.0`

```console
$ ./bin/ara4198 demo
Memories with Pets Chronicler
{"agent": "ara4198", "name": "Memories with Pets Chronicler", "inputs": [30.0, 12.0, 3.0, 7.0], "result": [18.0, 2.57, 30.0, 40.0]}
$ ./bin/ara4198 calculate 30.0 12.0 3.0 7.0 1
```

![Figura principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4198","port":41980}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (inglês padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os testes prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Dados do seu pet e seus nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: não substitui o veterinário e não dá diagnóstico nem tratamento. Decisões de saúde são com o veterinário; numa emergência, procure atendimento veterinário imediatamente. Suas fotos e histórias ficam neste aparelho: exporte um backup local sob seu controle e só compartilhe memórias publicamente quando quiser de verdade.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (conta central com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, um diff do gráfico e um build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (41xx · Pets, Animais Domésticos & Cuidado Animal).
