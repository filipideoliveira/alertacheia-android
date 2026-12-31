# AlertaCheia · Android

App Android do AlertaCheia, feito em Kotlin com Jetpack Compose para a Global Solution 2026.2 da FIAP.
A mesma tela também existe em Flutter: [alertacheia-flutter](https://github.com/filipideoliveira/alertacheia-flutter).

**Escolhido como o melhor projeto da turma.**

## Quem fez

Projeto em dupla. A equipe é a CulturaC6, da turma 3SIZ.

| Nome | Parte no projeto |
| --- | --- |
| Filipi de Oliveira | Apps Android e Flutter e arquitetura da solução (ArchiMate) |
| João Gabriel Silva dos Santos | API, banco de dados e redes |

Este repositório é só o app. Ele ainda não consome a API: usa dados de exemplo em memória.

## Tema da Global Solution

Desafio FIAP CitizenTech. O nosso problema são as enchentes.

## A solução

Quando chega o alerta de enchente, o morador desalojado precisa saber para qual abrigo ir. O AlertaCheia mostra numa tela só as regiões em alerta, os abrigos com vaga e a lista completa, filtrada pelo que ele precisa.

## Funcionalidades

- **Alerta de enchente:** faixa no topo com as regiões em alerta.
- **Rota segura:** abrigos com vaga e sem rua alagada no caminho, escolhidos por uma regra no repositório.
- **Filtro por necessidade:** chips de Todas, Acessível, Aceita pet, Atendimento médico, Bebês e crianças e Roupa seca e banho.
- **Lista de abrigos:** foto, nome, bairro, atendimentos e barra de ocupação, ordenada por vagas. Com 10 vagas ou menos, fica vermelho.

## Fluxo de telas

O app tem uma tela, a `HomeScreen`. Ela abre no alerta e na Rota segura. Ao tocar num chip, a lista abaixo mostra só os abrigos com aquele atendimento. "Todas" volta para a lista completa.

## Prints

| Início | Filtro "Aceita pet" | Fim da lista |
| --- | --- | --- |
| ![Início](docs/prints/01-inicio.png) | ![Filtro Aceita pet](docs/prints/02-filtro-aceita-pet.png) | ![Fim da lista](docs/prints/03-lista-lotado.png) |

## Fonte dos dados

Repositório em memória, a classe `AbrigoRepository`, com 8 abrigos fictícios de São Paulo. As fotos vêm do [Unsplash](https://unsplash.com) e são carregadas com Coil.

## Arquitetura e packages

```
br.com.filipideoliveira.alertacheia
├── MainActivity.kt            abre o app no tema e na HomeScreen
├── model/
│   ├── Categoria.kt           enum com os 5 atendimentos
│   └── Abrigo.kt              data class do abrigo
├── data/
│   └── AbrigoRepository.kt    dados, filtro, ordenação e regra da Rota segura
└── ui/
    ├── components/
    │   ├── AbrigoListItem.kt      card da lista vertical
    │   ├── CategoriaSelector.kt   chips do filtro
    │   ├── RotaSeguraSection.kt   alerta e faixa horizontal de destaques
    │   └── DestaqueCard.kt        card de cada destaque
    ├── screens/
    │   └── HomeScreen.kt          junta tudo e guarda a categoria escolhida
    └── theme/                     cores e tema do Material 3
```

O repositório filtra, ordena e decide os destaques. A `HomeScreen` guarda a categoria com `remember { mutableStateOf() }`, e os componentes só desenham o que recebem.

**Tecnologias:** Kotlin, Jetpack Compose, Material 3 e Coil 3.

## Como rodar

Rodar o módulo `app` num emulador ou celular com Android 7.0 ou superior.
