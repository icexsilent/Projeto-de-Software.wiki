# 🌍 Projeto ODS 13: Ação Contra a Mudança Global do Clima

**ODS Focado:** Objetivo 13 - Ação Contra a Mudança Global do Clima

**Valores Centrais:** Cooperação e Superação de Desafios.

---

## 📄 Documentação do Projeto

Nesta Wiki, você encontrará todo o material de planejamento e execução da nossa animação no software Alice, conforme as diretrizes do projeto.

| Seção | Conteúdo |
| :--- | :--- |
| **[[Storyboard Completo]]** | Roteiro detalhado, descrição de cenas e diálogos. (Diretriz 4) |
| **[[Planejamento e POO]]** | Detalhamento da aplicação dos 6 conceitos de Orientação a Objetos. (Diretriz 5 & 6) |
| **[[Apresentação em Vídeo]]** | Link para o nosso vídeo de explicação com a demonstração da animação e os Diagramas UML. (Diretriz 7) |

---

## 🎥 Animação em Destaque

Nossa animação explora como a cooperação entre diferentes "mundos" (o animal, o humano, o divino e o futuro) é essencial para combater o aquecimento global.

[INSERIR IMAGEM DA CENA PRINCIPAL]

---

# 💻 Planejamento de Implementação e POO no Alice

A implementação da nossa animação no Alice foi rigorosamente estruturada para aplicar os seis pilares da Programação Orientada a Objetos (POO).

---

## 1. Encapsulamento

**Conceito:** Proteger os dados internos de um objeto, permitindo o acesso apenas através de métodos públicos.

**Aplicação no Alice:**
Criamos métodos específicos para cada personagem (ex: `Pinguim.reclamarDoCalor()`). Quando chamamos esse método, ele executa uma sequência complexa (movimento, fala, mudança de expressão) sem que precisemos saber a lógica de programação interna. O usuário final (o animador) só precisa usar a "interface" (`reclamarDoCalor`).

## 2. Herança

**Conceito:** Criação de novas classes a partir de classes existentes, herdando propriedades e métodos.

**Aplicação no Alice:**
O **Pinguim**, o **Representante Humano** e a **Divindade** foram instanciados a partir de classes básicas do Alice (como `Biped` ou `Personagem`). Eles **herdam** métodos básicos como `move`, `turn` e `say`. Isso economiza código e garante que todos os seres vivos no projeto têm comportamentos fundamentais em comum.

## 3. Polimorfismo

**Conceito:** A capacidade de diferentes objetos responderem ao mesmo método (comando) de maneiras distintas.

**Aplicação no Alice:**
Todos os personagens usam o método **`say()`** (falar), mas o conteúdo falado e o papel na cena são únicos:
* **Pinguim.say():** Transmite o problema inicial (o derretimento).
* **Representante Humano.say():** Apresenta as soluções.
* O **comando é o mesmo**, mas a **ação (diálogo)** é polimórfica, variando conforme a classe do objeto.

---

## 4. Modularização

**Conceito:** Dividir o código em partes lógicas (módulos) menores e gerenciáveis.

**Aplicação no Alice:**
Estruturamos a animação em módulos (métodos de nível `world`):
1.  `world.cena_introducao()`: Pinguim e problema.
2.  `world.cena_interacao()`: Diálogo com o Representante e a Divindade.
3.  `world.cena_solucoes()`: Ações de concorrência e o Representante do Futuro.
Isso garante que cada parte da história possa ser editada sem afetar as outras.

## 5. Concorrência

**Conceito:** Execução de múltiplas tarefas (ações) simultaneamente, e não em sequência.

**Aplicação no Alice:**
Usamos o bloco **`Do together`** em momentos chave da animação:
* O **Pinguim** se movimenta (`move`) e **fala** (`say`) ao mesmo tempo.
* O **Representante Humano** e a **Divindade** podem se posicionar (`move`) em paralelo enquanto o narrador explica a cena.

## 6. Persistência de Estado

**Conceito:** Manutenção de uma propriedade ou condição de um objeto (seu estado) ao longo do tempo ou de uma cena para outra.

**Aplicação no Alice:**
* A **Divindade** (ou a Geleira, se estiver no seu projeto) mantém sua propriedade de **escala** (tamanho) alterada pelo calor até que as soluções a façam retornar.
* O **Representante do Futuro** mantém seu **diálogo e aparência** inalterados (seu estado de "solução") até o final do projeto.

---

# 🎥 Vídeo de Apresentação e Demonstração

Assista abaixo ao nosso vídeo que demonstra a animação finalizada e explica detalhadamente a aplicação dos conceitos de Programação Orientada a Objetos (POO).

---

## Assista ao Vídeo

https://youtu.be/YityvmLyL-g