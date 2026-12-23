<h1 align="center">Logos das operadoras do Brasil em SVG</h1>

<p align="center">
  Vivo, Claro, TIM, Algar Telecom, Sercomtel, Correios e Claro tv.<br>
  Vetores leves, no mesmo tamanho e prontos para colar no seu projeto.
</p>

<p align="center">
  <img src="./preview.svg" alt="Logos de Vivo, Claro, TIM, Algar Telecom, Sercomtel, Correios e Claro tv" width="900">
</p>

<p align="center">
  <a href="https://github.com/lucianomaynard/logos-operadoras-brasil/archive/refs/heads/main.zip"><strong>Baixar tudo em ZIP</strong></a>
</p>

Vai montar uma tela de recarga, um seletor de operadora, um comparador de planos ou um painel de telefonia? Aqui você encontra as logos em um só lugar, sem precisar caçar arquivo por arquivo nem acertar o tamanho de cada uma.

## O que você encontra aqui

- **SVG de verdade:** nítido em qualquer tamanho, da lista no celular ao telão.
- **Tamanho padronizado:** todos os arquivos têm 240×80, com a proporção original preservada. As logos se alinham sem ajustes no CSS.
- **Arquivos leves:** de 3 a 12 KB cada, sem scripts, imagens embutidas ou fontes externas.
- **Fundo transparente.**

## Logos disponíveis

| Marca | Arquivo | Cor principal no arquivo |
| --- | --- | --- |
| Vivo | [`vivo.svg`](./logos/vivo.svg) | `#78009D` |
| Claro | [`claro.svg`](./logos/claro.svg) | `#E12F20` |
| TIM | [`tim.svg`](./logos/tim.svg) | `#004C97` e `#EB0028` |
| Algar Telecom | [`algar.svg`](./logos/algar.svg) | `#0068A6` |
| Sercomtel | [`sercomtel.svg`](./logos/sercomtel.svg) | `#2A3E92` |
| Correios (Correios Celular) | [`correios.svg`](./logos/correios.svg) | `#06416A` e `#FFD500` |
| Claro tv | [`claro_tv.svg`](./logos/claro_tv.svg) | `#D52B1E` e preto |

## Como usar

### Direto da internet, sem baixar nada

```html
<img
  src="https://cdn.jsdelivr.net/gh/lucianomaynard/logos-operadoras-brasil@main/logos/vivo.svg"
  alt="Vivo" width="120" height="40">
```

Para usar outra marca, troque `vivo.svg` pelo nome do arquivo na tabela.

### No seu projeto

Baixe o ZIP, copie a pasta `logos` e aponte para o arquivo:

```html
<img src="/logos/tim.svg" alt="TIM" width="120" height="40">
```

### Em um README do GitHub

```markdown
![Claro](https://raw.githubusercontent.com/lucianomaynard/logos-operadoras-brasil/main/logos/claro.svg)
```

### Escolhendo a logo pelo nome da operadora

```js
const BASE = 'https://cdn.jsdelivr.net/gh/lucianomaynard/logos-operadoras-brasil@main/logos';

const LOGOS = {
  vivo: 'vivo.svg',
  claro: 'claro.svg',
  tim: 'tim.svg',
  algar: 'algar.svg',
  sercomtel: 'sercomtel.svg',
  correios: 'correios.svg',
  'claro tv': 'claro_tv.svg',
};

function logoDaOperadora(nome) {
  const arquivo = LOGOS[nome.trim().toLowerCase()];
  return arquivo ? `${BASE}/${arquivo}` : null;
}
```

## Dicas

- **Mantenha a proporção 3:1:** 240×80, 180×60, 120×40 ou 90×30.
- **Prefira fundo claro.** O "tv" da Claro tv é preto e o nome dos Correios é azul-escuro, então os dois quase somem em fundo escuro. Nesse caso, coloque a logo sobre um cartão branco.
- **Não mude cores nem distorça as logos.** Cada marca tem o próprio manual de uso.

## Marcas e direitos

Este é um projeto independente, **sem vínculo, patrocínio ou aprovação das empresas citadas**. As logos e os nomes são marcas dos seus respectivos donos e estão reunidos aqui apenas para identificar cada operadora.

Você pode baixar e usar o pacote livremente, mas este repositório não concede direitos sobre as marcas. Não use as logos de forma que sugira parceria ou aprovação que não exista. Para campanhas, produtos ou material publicitário, consulte o manual de marca da empresa.

Os textos e os exemplos de código estão sob a licença MIT. Os detalhes estão em [`LICENSE.md`](./LICENSE.md).

Representa uma das marcas e quer pedir correção ou remoção? [Abra uma issue](https://github.com/lucianomaynard/logos-operadoras-brasil/issues/new).

## Como contribuir

Faltou uma operadora ou alguma logo mudou? [Abra uma issue](https://github.com/lucianomaynard/logos-operadoras-brasil/issues/new) ou envie um pull request com:

1. o SVG em `logos/`, com nome em minúsculas e sem acentos;
2. `width="240" height="80" preserveAspectRatio="xMidYMid meet"` e o `viewBox` original;
3. o link da fonte da logo, de preferência o site da própria empresa.

Se o pacote ajudou você, deixe uma estrela para que mais gente o encontre.
