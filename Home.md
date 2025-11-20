# Rede Mais Social — Documento de Planejamento & Especificação

## 1. Resumo do projeto

A Rede Mais Social é uma plataforma digital voltada a conectar voluntários, beneficiários e organizações do terceiro setor, facilitando a organização de iniciativas sociais, ampliando o alcance de campanhas e fortalecendo a colaboração comunitária.
A solução contempla cadastro de usuários e instituições, divulgação e gestão de campanhas e eventos, recomendações automáticas de oportunidades de auxílio, além de uma arquitetura pensada para segurança, escalabilidade e boa experiência de uso.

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
- **MySQL** (banco de dados)

---

## 4. Estrutura de Trabalho e Entregas
| Semana | Atividade                          | Responsável |
|--------|-------------------------------------|-------------|
| 1      | Definição do tema                  | Rodrigo     |
| 2      | Protótipo das telas                | Vinícius    |
| 3 a 5  | Modelagem (Casos de Uso, AULS, BPMN, MER) | Ambos |
| 4      | Estrutura GitHub (repo + wiki)     | Rodrigo     |
| 5      | Frontend (telas básicas)           | Vinícius    |
| 6    | Entrega final + Apresentação       | Ambos       |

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

# Fluxo de Telas – Rede Mais Social

## 1. Tela de Login / Cadastro
- **Elementos principais:**
  - Logo da plataforma no topo
  - Campo **E-mail**
  - Campo **Senha**
  - Seleção do perfil de usuário (Voluntário, Beneficiário ou ONG) com checkbox ou botões estilizados
  - Botão **Entrar** (azul, destaque)
  - Link **Criar nova conta** abaixo do botão principal

---

## 2. Tela Inicial
- **Cabeçalho:**
  - Logo da plataforma
  - Menu hambúrguer lateral

- **Atalhos principais (cards coloridos):**
  - Campanhas
  - Eventos
  - Doações

- **Conteúdo em destaque (feed rolável):**
  - Cards com:
    - Imagem representativa
    - Nome da ONG
    - Breve descrição
    - Número de apoiadores e curtidas
    - Botão **Apoiar** (verde)

- **Navegação inferior (barra fixa):**
  - Ícones para: Início | Eventos | Doações | Perfil

---

## 3. Tela de Campanhas
- **Abas de navegação:**
  - **Campanhas Ativas** | **Eventos**

- **Cards de campanhas/eventos:**
  - Imagem
  - Nome da ONG ou Evento
  - Breve descrição
  - Informações adicionais: nº de apoiadores, curtidas
  - Botão **Apoiar** (verde)

- **Organização:**
  - Lista rolável permitindo visualizar múltiplas campanhas

---

## 4. Tela de Perfil
- **Cabeçalho:**
  - Logo da plataforma
  - Menu no topo

- **Informações principais:**
  - Foto de perfil (circular e centralizada)
  - Nome do usuário
  - Tipo de perfil (Voluntário, Beneficiário ou ONG)

- **Contatos:**
  - Telefone
  - E-mail

- **Organização vinculada (quando aplicável):**
  - Nome da ONG/Instituição

- **Botão Editar:**
  - Azul, posicionado abaixo das informações principais

- **Expansão futura:**
  - Seção **Minhas campanhas / eventos apoiados**
------------------


<img width="1000" height="600" alt="ChatGPT Image 14 de nov  de 2025, 20_38_57" src="https://github.com/user-attachments/assets/d0fec969-8b6e-4c11-8da7-cc6ee782ce71" />


-----------------------------------------------------
### 5. Diagrama De Classe 

Cenário A – Voluntário (Buscar oportunidades e se candidatar)
 
<img width="1472" height="814" alt="image" src="https://github.com/user-attachments/assets/5d982a82-2395-4404-971f-5c51e2afbda0" />

O diagrama representa o ponto de vista do **Voluntário**, que busca campanhas e se candidata a vagas.  
Cada **Voluntário** possui um **PerfilVoluntario** com suas **Habilidades**, e utiliza um **FiltroBusca** para encontrar campanhas disponíveis.  
Ao encontrar uma **Vaga**, o voluntário cria uma **Candidatura**, que fica registrada junto a possíveis **Requisitos de Habilidade** da vaga.  
Esse cenário cobre o fluxo de **pesquisa, candidatura e registro individual de cada voluntário**.

------------------------------------------------------
##  Cenário B – ONG (Publicar campanhas e gerenciar candidaturas)

<img width="1087" height="1211" alt="image" src="https://github.com/user-attachments/assets/8198efa3-db82-4396-9c7e-82f782e6820d" />

Esse diagrama mostra o ponto de vista da **ONG**, responsável por publicar **Campanhas** e suas **Vagas**.  
Cada vaga mantém uma **ListaCandidatos**, composta por várias **Candidaturas** recebidas de voluntários.  
A ONG utiliza **Critérios de Triagem** para classificar as candidaturas e consulta o **HistoricoCandidatura** para acompanhar o progresso de cada voluntário no processo.  
Após as ações, a ONG também pode registrar uma **AvaliaçãoVoluntario** sobre o desempenho dos participantes.  
O foco aqui é o **gerenciamento e seleção de candidatos**.

------------------------------------------------------
 ##  Cenário Consolidado – Integração ONG e Voluntário

<img width="2064" height="831" alt="jLTFSzl63xthKs3oEyJvjNR_pFIYgJsXAJbHQaiUA_MXDtW9IKZ8NGMxLAT9-zrBxQmfGI5bvr0U90l0Sl4U7h3hrpwWXBeg1u53IN171S4DieUvCumbdCA8SIbO8JIUl4JloSD9xgfrIS5z3-G3bmxMuXRalHDyDHZuZspNA5Y1sIwuHFDnAQwsHUvA9_2_gwkhd_Fygp0d1KaA-IK-Uo5-XONxa-qIWjI (1)" src="https://github.com/user-attachments/assets/7d990aab-bd37-4cad-b7fe-fc63008729fd" />

O diagrama consolidado integra os dois cenários anteriores, mostrando a visão global do sistema.  
Nele, **Voluntário** e **ONG** herdam de **Usuário**, unificando atributos comuns (como nome, e-mail e telefone).  
O **Voluntário** possui perfil, habilidades e candidaturas; a **ONG** cria campanhas e vagas com seus respectivos requisitos.  
Cada **Vaga** mantém uma **ListaCandidatos** para triagem, apoiada por **Critérios de Triagem**, **Histórico de Candidaturas** e avaliações pós-campanha (**AvaliaçãoVoluntário** e **AvaliaçãoCampanha**).  
Esse modelo sintetiza **todo o domínio da Rede Mais Social**, incluindo **busca, candidatura, triagem e avaliação**, cobrindo ambos os casos de uso solicitados pela professora.

-----------------------------------------------------

 ##  Cadastro e Candidatura

<img width="1257" height="1294" alt="teste" src="https://github.com/user-attachments/assets/f4d36daa-f7cc-4744-8637-a5921147eff6" />

O diagrama de sequência ilustra o fluxo detalhado de interações para dois processos críticos da plataforma: o Cadastro de um novo Candidato e a sua Candidatura a uma Campanha. Ele detalha a comunicação entre os cinco componentes principais: o Candidato (ator), a GuiCandidato (interface), o CtrlCandidato (controlador), a EntCandidato (entidade de dados) e o EmailSvc (serviço de e-mail).

**O fluxo é dividido em quatro fases principais:**

 * **Cadastro de Candidato:** O processo inicia quando o Candidato insere seu e-mail e senha. O sistema verifica se o e-mail já existe (buscarExistente). Caso negativo, a interface exibe o formulário de cadastro, permitindo ao candidato enviar seus documentos (enviarDocs), que são validados e armazenados.

 * **Cadastro Completo:** O candidato preenche o restante dos seus dados (nome, telefone, habilidades, etc.). Esses dados são validados e armazenados.

 * **Aceite e Confirmação:** O candidato aceita os termos (aceitarTermos). O sistema então atualiza o status do usuário para "ativo" (updateStatus(ativo)) e dispara um e-mail de boas-vindas através do EmailSvc. O candidato recebe a mensagem de "Cadastro finalizado com sucesso".

 * **Candidatura:** Já logado, o candidato seleciona uma campanha (selecionarCampanha). O sistema busca os dados da vaga, armazena o interesse do usuário (armazenarCandidatura) e, por fim, um e-mail de confirmação da candidatura é enviado ao usuário, que vê na tela a mensagem "Candidatura enviada".

