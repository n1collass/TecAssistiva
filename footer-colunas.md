# Colunas do Footer

## Estrutura geral
O footer é organizado em 5 blocos principais, distribuídos em colunas responsivas.

---

## 1. Coluna Institucional (Bloco Principal)

### Elementos
- Logo do projeto
- Nome: Tecnologia Assistiva CEFET-RJ
- Descrição: Projeto de extensão do CEFET-RJ dedicado à adaptação de brinquedos, à inclusão infantil e à democratização do acesso à tecnologia assistiva.
- Frase inspiradora (variar conforme escolha da equipe):
  - "Transformando tecnologia em inclusão."
  - "Cada adaptação cria novas possibilidades."
  - "A brincadeira também deve ser acessível."
  - "Incluir é abrir caminhos para a infância."
  - "Tecnologia com propósito muda vidas."
  - "Brincar com autonomia também é um direito."
- Texto de reforço: Tecnologia assistiva também é cuidado, participação e direito ao brincar.

### Comportamento responsivo
- Desktop: Largura expandida, primeiro bloco visual
- Tablet: Largura normal
- Mobile: Largura total, primeiro elemento

---

## 2. Coluna de Navegação Rápida

### Subcoluna 2.1 - Conheça o Projeto
- Home
- Sobre
- Tecnologia Assistiva

### Subcoluna 2.2 - Veja as Ações
- Brinquedos
- Eventos
- Impacto

### Subcoluna 2.3 - Conecte-se
- Equipe
- Parceiros
- Contato

### Links Institucionais Secundários
- Transparência
- Doações
- Acessibilidade
- Mapa do site

### Comportamento responsivo
- Desktop: 3 subcolunas paralelas + links secundários
- Tablet: 2 colunas (primeiras 3 subcolunas agrupadas, secundários abaixo)
- Mobile: Lista única, vertical, em sequência

---

## 3. Coluna de Redes Sociais

### Rede Principal
- **Instagram**
  - Ícone + rótulo textual: "Acompanhe no Instagram"
  - CTA: Acompanhe o projeto no Instagram
  - Texto de apoio: Veja bastidores, eventos e novas adaptações

### Redes Futuras (estrutura pronta para expansão)
- YouTube
- LinkedIn
- Facebook

### Comportamento responsivo
- Desktop: Ícones com rótulos, destacado visualmente
- Tablet: Ícones + rótulos textuais
- Mobile: Rótulos textuais + ícones, acompanhados de links explicativos

### Acessibilidade
- Cada ícone acompanhado de texto descritivo
- Alto contraste entre ícone e fundo
- Áreas de toque generosas em mobile
- Alt text ou aria-label para leitores de tela

---

## 4. Coluna de Contato Institucional

### Elementos principais
- **E-mail institucional**
  - CTA: Fale com a equipe para voluntariado, parcerias, eventos e informações institucionais.
  - Botão: "Enviar mensagem"

- **Localização**
  - Texto: Projeto vinculado ao CEFET-RJ

- **Chamada à ação**
  - CTA para voluntários: "Quero colaborar com o projeto"
  - Convite de participação: Este espaço deve convidar colaboração sem parecer comercial

### Comportamento responsivo
- Desktop: Bloco independente, à direita ou abaixo da navegação
- Tablet: Posicionado após navegação ou em coluna própria
- Mobile: Elemento final antes do copyright, com padding adequado

---

## 5. Bloco Copyright (Faixa Final)

### Elementos
- Símbolo de copyright ©
- Ano automático (2026)
- Nome do projeto: Tecnologia Assistiva CEFET-RJ
- Texto institucional (escolher uma opção):
  - "Promovendo inclusão através da tecnologia."
  - "Tecnologia com propósito social."
  - "Cada adaptação cria novas possibilidades."
  - "Desenvolvendo inclusão com cuidado, técnica e humanidade."

### Exemplo final
© 2026 Tecnologia Assistiva CEFET-RJ. Desenvolvendo inclusão com cuidado, técnica e humanidade.

### Tom
- Formal o suficiente para credibilidade
- Discreto, mas não frio
- Curto para não competir com blocos anteriores

### Comportamento responsivo
- Desktop: Centralizado ou alinhado à esquerda
- Tablet: Centralizado, largura total
- Mobile: Centralizado, fonte legível sem zoom

---

## Resumo da Distribuição Visual

### Desktop (4+ colunas)
```
[Institucional] [Navegação] [Redes] [Contato]
[Institucional] [Navegação] [Redes] [Contato]
[Institucional] [Navegação] [Redes] [Contato]
[————————————— Copyright ————————————]
```

### Tablet (2 colunas)
```
[Institucional] [Navegação]
[Redes Sociais] [Contato]
[———— Copyright ————]
```

### Mobile (empilhado)
```
[Institucional]
[Navegação]
[Redes Sociais]
[Contato]
[Copyright]
```

---

## Notas de Implementação
- Todos os links devem ter hover states com transição suave
- Foco de teclado deve ser visível em todos os elementos interativos
- Contraste deve ser alto para acessibilidade
- Ícones sociais devem ser acompanhados de texto descritivo
- O footer deve aparecer em todas as páginas com consistência visual
- Nenhuma informação importante pode estar escondida apenas em hover
