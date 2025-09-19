# Rede Mais Social — Documento de Planejamento & Especificação

## 1. Resumo do projeto
**Rede Mais Social** é uma plataforma digital que conecta voluntários, beneficiários e ONGs a fim de facilitar organização de iniciativas sociais, aumentar alcance de campanhas e promover colaboração comunitária. A solução inclui cadastro, divulgação de campanhas e eventos, recomendações automáticas de auxílio, e preocupação com segurança, escalabilidade e usabilidade.

**Integrantes**
- Rodrigo Piloto Medeiros – RA 10387326  
- Vinícius Rampazi De Oliveira – RA 10426499

---

## 2. Objetivos
### Geral
Desenvolver uma plataforma digital que facilite o encontro entre voluntários e beneficiários.

### Específicos
- Sistema de cadastro para Voluntários, Beneficiários e ONGs.
- Divulgação de campanhas e eventos sociais.
- Recomendações automáticas de auxílio.
- Garantir segurança, escalabilidade e usabilidade.

---

## 3. Ferramentas / Tech stack
- **GitHub** (repositório + wiki)
- **Figma/Canva** (protótipos)
- **Trello** (gestão de tarefas)
- **Node.js** (backend)
- **React** (frontend)
- **MySQL** (banco de dados)

---

## 4. Estrutura de Trabalho e Entregas
| Semana | Atividade                          | Responsável |
|--------|-------------------------------------|-------------|
| 1      | Definição do tema                  | Rodrigo     |
| 2      | Protótipo das telas                | Vinícius    |
| 3 a 5  | Modelagem (Casos de Uso, AULS, BPMN, MER) | Ambos |
| 4      | Estrutura GitHub (repo + wiki)     | Rodrigo     |
| 5      | Backend (API + Banco)              | Rodrigo     |
| 6      | Frontend (telas básicas)           | Vinícius    |
| 7      | Integração Backend e Frontend      | Ambos       |
| 8      | Testes ajustados                   | Ambos       |
| 9      | Entrega final + Apresentação       | Ambos       |

---

## 5. Divisão de Tarefas
- **Rodrigo**: Modelagem, estruturação do repositório, desenvolvimento do backend, integração final.  
- **Vinícius**: Protótipo (Figma/Canva), desenvolvimento do frontend, apoio na integração, documentação complementar.  

---

## 6. Lista de Classes Identificadas
### Usuário (superclasse)
- id
- nome
- email
- senha
- telefone

### Voluntário (herda de Usuário)
- habilidades
- disponibilidade

### Beneficiário (herda de Usuário)
- necessidade
- endereço

### ONG
- id
- nome
- cnpj
- contato

### Campanha
- id
- título
- descrição
- data início
- data fim

### Evento
- id
- nome
- data
- local

### Doação
- id
- tipo
- valor
- data

---

## 7. Fluxo de Telas – Rede Mais Social
### 1. Login / Cadastro
- Logo da plataforma no topo  
- Campos de entrada: E-mail e Senha  
- Seleção do perfil de usuário: Voluntário, Beneficiário ou ONG  
- Botão **Entrar** em destaque  
- Link "Criar nova conta"

### 2. Tela Inicial
- Cabeçalho: Logo + menu hambúrguer  
- Atalhos principais: Campanhas, Eventos, Doações, Perfil  
- Cards com imagem, ONG, breve descrição, apoiadores e botão **Apoiar**  
- Navegação inferior com ícones

### 3. Campanhas
- Abas: **Campanhas Ativas | Eventos**  
- Lista rolável de cards com imagem, nome, descrição, apoiadores  
- Botão **Apoiar** em destaque

### 4. Perfil
- Foto circular  
- Nome + tipo de perfil  
- Contatos  
- Organização vinculada (quando aplicável)  
- Botão **Editar**  
- Seção “Minhas campanhas / eventos apoiados” (expansão futura)

---

## 8. Regras de Negócio
- **RN1**: Contas só criadas após validação do e-mail e aprovação da afiliação.  
- **RN2**: Link de validação válido por 24h.  
- **RN3**: Voluntários pessoas físicas não podem ter antecedentes criminais.  
- **RN4**: Voluntários **pessoas jurídicas** devem entregar certidões negativas de probidade administrativa e de ineligibilidade.  
- **RN5**: ONGs também devem entregar certidões negativas de probidade administrativa e de ineligibilidade.  

---

## 9. Casos de Uso (com Pessoa Jurídica)
### UC002 – Solicita Afiliação (Voluntário)
Fluxo principal: cadastro, preenchimento de formulários, aceite de termos, validação de e-mail.

**Fluxo alternativo — Pessoa Jurídica (CNPJ):**
1. Sistema exibe campo para anexar certidões negativas.  
2. Sistema exibe formulário para dados do **Representante Legal** (nome, e-mail, identificação).  
3. Candidato anexa documentos e preenche os dados.  
4. Sistema valida e armazena.  
5. Fluxo retorna ao passo principal da afiliação.

---

### UC003 – Aprova Afiliação (Rede Mais Social)
Fluxo principal: representante analisa candidato, aprova ou rejeita, gera login e envia e-mail com resultado.

**Pessoa Jurídica / ONG:**
1. Representante da R+S verifica certidões enviadas.  
2. Se válidas → candidato aprovado, recomendações geradas.  
3. Se inválidas → candidato rejeitado, motivo armazenado e enviado por e-mail.  

---

## **Protótipo de telas**

**Página De login**

<img width="230" height="524" alt="image" src="https://github.com/user-attachments/assets/94eb5ba8-f1e0-4657-987b-7fe3a44c63ef" />


**Página De Inicial**

<img width="273" height="531" alt="image" src="https://github.com/user-attachments/assets/f96a9164-5dfc-4922-bbc2-20218ee306d7" />


**Campanhas**

<img width="273" height="531" alt="image" src="https://github.com/user-attachments/assets/6b8a0252-acac-4f96-835c-b64543c9e77b" />


**Página de Perfil**

<img width="257" height="526" alt="image" src="https://github.com/user-attachments/assets/6f9844ed-3006-4ab4-8633-0605a14b799f" />

