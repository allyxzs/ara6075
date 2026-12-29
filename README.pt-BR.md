# Curador de Saúde no Bairro · ARA 6075

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6075/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6075/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Curador de Saúde no Bairro logo">

**Organizador de receitas e retornos médicos.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Organizador de receitas e retornos médicos. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Uma pasta por pessoa, receita mais nova por cima, data do retorno onde o olho bate primeiro — ordem é metade da adesão.
- Nunca mude uma dose porque a pasta está arrumada: dúvida sobre remédio vai para quem prescreveu ou para o farmacêutico.
- Progresso é informação, não pressão: uma semana mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60750> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Receitas e retornos a organizar** = `24.0`
- **Já organizados** = `10.0`
- **Organizados por semana** = `2.0`
- **Semanas de organização** = `5.0`

Saídas:

- **Falta organizar**: `14.0`
- **Necessário por semana**: `2.8`
- **Projeção de organizados**: `20.0`
- **Progresso até aqui (%)**: `41.67`

```console
$ ./bin/ara6075 demo
Curador de Saúde no Bairro
{"agent": "ara6075", "name": "Neighborhood Health Curator", "inputs": [24.0, 10.0, 2.0, 5.0], "result": [14.0, 2.8, 20.0, 41.67]}
$ ./bin/ara6075 calculate 24.0 10.0 2.0 5.0 1
```

![Número principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6075","port":60750}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números. Rota desconhecida responde JSON 404, método errado em rota conhecida JSON 405, entrada inválida JSON 400.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus dados nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Organizador educativo e local: sem contas, sem rastreamento, e nenhum dado de saúde sai deste aparelho. Não substitui profissional de saúde nem serviços de emergência e não dá recomendação médica personalizada. Em emergência, ligue para os serviços de emergência. Nunca mude uma dose porque a pasta está arrumada: dúvida sobre remédio vai para quem prescreveu ou para o farmacêutico.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de variante, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (60xx · Bairro, Cidade & Vida Urbana).
