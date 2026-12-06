<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/gatetk-logo-dark.svg">
    <img alt="gateTK" src="docs/img/gatetk-logo-light.svg" width="320">
  </picture>
</p>

<p align="center">
  <b>SDK do gateTK: o API gateway self-hosted da Thinwork.</b><br>
  Controle, observabilidade e governança do tráfego de APIs, no seu ambiente.
</p>

<p align="center">
  <a href="https://gatetk.com"><img alt="gatetk.com" src="https://img.shields.io/badge/gatetk.com-0F6EF4?style=for-the-badge"></a>
  <a href="mailto:contato@thinwork.com.br?subject=gateTK"><img alt="Falar com a Thinwork" src="https://img.shields.io/badge/Falar_com_a_Thinwork-57606a?style=for-the-badge"></a>
</p>

<p align="center">
  <a href="#o-que-é-o-gatetk">O que é</a> ·
  <a href="#o-que-este-sdk-vai-cobrir">Escopo</a> ·
  <a href="#estado-e-roteiro">Estado e roteiro</a> ·
  <a href="#contribua">Contribua</a>
</p>

<p align="center">
  <a href="LICENSE"><img alt="Licença Apache-2.0" src="https://img.shields.io/badge/licen%C3%A7a-Apache--2.0-blue"></a>
  <img alt="Estado: em preparação" src="https://img.shields.io/badge/estado-em_prepara%C3%A7%C3%A3o-B45309">
</p>

<p align="center">
  Um produto <a href="https://thinwork.com.br">Thinwork</a> ·
  <a href="https://gatetk.com">gatetk.com</a> ·
  <a href="mailto:contato@thinwork.com.br">contato@thinwork.com.br</a>
</p>

> [!IMPORTANT]
> **Estado do SDK:** este repositório ainda não tem código nem pacote publicado. O **gateTK** em si roda em produção há 6 anos, em alta disponibilidade; o que está em preparação é o SDK aberto. Veja [Estado e roteiro](#estado-e-roteiro).

## O que é o gateTK

O **gateTK** é o API gateway self-hosted da Thinwork. Ele fica entre quem chama as suas APIs (aplicações web, apps móveis, parceiros) e os serviços que respondem, e concentra num só ponto o que hoje fica espalhado entre equipes: roteamento, acesso, limites e registros.

| | |
|---|---|
| **Self-hosted** | Roda no seu ambiente, sob o seu controle. |
| **Em produção** | 6 anos em produção, em alta disponibilidade. |
| **Ecossistema** | Parte do trio Thinwork: [dbSlice](https://dbslice.net) move os dados, gateTK controla o tráfego, [ZeroDLQ](https://zerodlq.com) recupera as falhas. |

## O que este SDK vai cobrir

O objetivo é dar às equipes uma forma aberta e versionada de automatizar o gateTK a partir do próprio código e dos pipelines:

- **Configuração como código:** descrever rotas e políticas em arquivos versionados e validá-los antes de publicar.
- **Automação de publicação:** publicar, acompanhar e reverter mudanças de rota em pipelines de CI/CD.
- **Consulta operacional:** ler o estado dos nós, métricas resumidas e a trilha de auditoria.

As linguagens e o contrato da API serão publicados aqui com a primeira versão.

## Estado e roteiro

| Item | Estado |
|---|---|
| gateTK (produto) | Em produção há 6 anos |
| Contrato público da API para o SDK | Em definição |
| Primeira versão do SDK | Em preparação |
| Pacotes em registro (NuGet, npm etc.) | Ainda não publicados |

Quer ser avisado da primeira versão ou tem um caso de uso para o SDK? Abra uma [issue](https://github.com/thinwrok/gatetk_sdk/issues) ou escreva para [contato@thinwork.com.br](mailto:contato@thinwork.com.br?subject=gateTK%20SDK).

## Contribua

Ideias de uso, casos reais e perguntas ajudam a desenhar o SDK. Antes de abrir um *pull request*, leia o [guia de contribuição](https://github.com/thinwrok/.github/blob/main/CONTRIBUTING.md). Vulnerabilidades seguem a [política de segurança](https://github.com/thinwrok/.github/blob/main/SECURITY.md), nunca por *issue* pública.

Quem contribui aparece em [Contributors](https://github.com/thinwrok/gatetk_sdk/graphs/contributors).

## Licença

[Apache-2.0](LICENSE). gateTK e Thinwork são marcas da Thinwork Tecnologia da Informação; a licença não concede uso das marcas.

## Sobre a Thinwork

A [Thinwork](https://thinwork.com.br) faz engenharia de software desde 2007, em São Paulo. Produtos: [dbSlice](https://dbslice.net), [gateTK](https://gatetk.com) e [ZeroDLQ](https://zerodlq.com).
