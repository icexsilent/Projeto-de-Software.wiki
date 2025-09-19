 # Rede Mais Social  

**Descrição**  

Uma plataforma digital que aproxima voluntários, beneficiários e ONGs, transformando solidariedade em ação. Nosso objetivo é facilitar a organização de iniciativas sociais, ampliar o alcance das campanhas e promover uma sociedade mais inclusiva e colaborativa.  

---

## Integrantes  
- **Rodrigo Piloto Medeiros** – RA 10387326 
- **Vinícius Rampazi De Oliveira** – RA 10426499  

---

## Planejamento do Desenvolvimento  

**Objetivo Geral**  
Desenvolver uma plataforma digital que facilite o encontro entre voluntários e beneficiários.  

**Objetivos Específicos**  
- Criar um sistema de cadastro de voluntários, beneficiários e ONGs.  
- Permitir a divulgação de campanhas e eventos sociais.  
- Implementar recomendações automáticas de auxílio.  
- Garantir segurança, escalabilidade e usabilidade.  

**Ferramentas**  
- GitHub (repositório + wiki)  
- Figma/Canva (protótipos)  
- Trello (tarefas)  
- Node.js + React + MySQL  

---

## Estrutura de Trabalho e Entregas  

| Semana | Atividade | Responsável |
|--------|-----------|-------------|
| 1 | Definição do tema | Rodrigo |
| 2 | Protótipo das telas | Vinícius |
| 3 a 5 | Modelagem (Casos de Uso, AULS, BPMN, MER) | Ambos |
| 4 | Estrutura GitHub (repo + wiki) | Rodrigo |
| 5 | Backend (API + Banco) | Rodrigo |
| 6 | Frontend (telas básicas) | Vinícius |
| 7 | Integração Backend e Frontend | Ambos |
| 8 | Testes ajustados | Ambos |
| 9 | Entrega final + Apresentação | Ambos |

---

## Divisão de Tarefas  

- **Rodrigo**: Modelagem, estruturação do repositório, desenvolvimento do backend, integração final.  
- **Vinícius**: Protótipo (Figma/Canva), desenvolvimento do frontend, apoio na integração, documentação complementar.  

-----------
## Lista de Classes Identificadas  

1. **Usuário** (superclasse)  
   - id  
   - nome  
   - email  
   - senha  
   - telefone  

2. **Voluntário** (herda de Usuário)  
   - habilidades  
   - disponibilidade  

3. **Beneficiário** (herda de Usuário)  
   - necessidade  
   - endereço  

4. **ONG**  
   - id  
   - nome  
   - cnpj  
   - contato  

5. **Campanha**  
   - id  
   - título  
   - descrição  
   - data início  
   - data fim  

6. **Evento**  
   - id  
   - nome  
   - data  
   - local  

7. **Doação**  
   - id  
   - tipo  
   - valor  
   - data  

# Fluxo de Telas – Rede Mais Social

## 1. Login / Cadastro
**Elementos principais:**
- Logo da plataforma no topo  
- Campos de entrada: **E-mail** e **Senha** com ícones representativos  
- Seleção do perfil de usuário: **Voluntário, Beneficiário ou ONG** (checkbox ou botões estilizados)  
- Botão **Entrar** em destaque (cor azul)  
- Link **Criar nova conta** abaixo do botão principal  

---

## 2. Tela Inicial
**Cabeçalho:** Logo e menu hambúrguer no topo  

**Atalhos principais (em cards coloridos):**
- Campanhas  
- Eventos  
- Doações  
- Perfil  

**Conteúdo em destaque:**  
- Cards com imagem, nome da ONG, breve descrição, quantidade de apoiadores e botão Apoiar  

**Navegação inferior (barra fixa):**  
- Ícones para acesso rápido às principais seções  

---

## 3. Campanhas
**Abas de navegação:**  
- Campanhas Ativas | Eventos  

**Cards de campanhas/eventos:**  
- Imagem representativa  
- Nome da ONG ou Evento  
- Breve descrição  
- Informações adicionais: número de apoiadores, curtidas  
- Botão **Apoiar** em destaque (verde)  

**Organização:**  
- Lista rolável, permitindo visualizar várias campanhas  

---

## 4. Perfil
**Cabeçalho:** Logo e menu no topo  

**Foto de perfil:** Circular e centralizada  

**Informações do usuário:**  
- Nome e tipo de perfil (Voluntário, Beneficiário ou ONG)  
- Contatos (telefone, e-mail)  
- Organização vinculada (quando aplicável)  

**Botão Editar:** azul, fixado abaixo das informações principais  

**Possível expansão:**  
- Incluir seção *Minhas campanhas / eventos apoiados*  

## **Protótipo de telas**

**Página De login**

<img width="230" height="524" alt="image" src="https://github.com/user-attachments/assets/94eb5ba8-f1e0-4657-987b-7fe3a44c63ef" />


**Página De Inicial**

<img width="273" height="531" alt="image" src="https://github.com/user-attachments/assets/f96a9164-5dfc-4922-bbc2-20218ee306d7" />


**Campanhas**

<img width="273" height="531" alt="image" src="https://github.com/user-attachments/assets/6b8a0252-acac-4f96-835c-b64543c9e77b" />


**Página de Perfil**

<img width="257" height="526" alt="image" src="https://github.com/user-attachments/assets/6f9844ed-3006-4ab4-8633-0605a14b799f" />
