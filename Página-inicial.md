 # Rede Mais Social  

**Descrição**  

Uma plataforma digital que aproxima voluntários, beneficiários e ONGs, transformando solidariedade em ação. Nosso objetivo é facilitar a organização de iniciativas sociais, ampliar o alcance das campanhas e promover uma sociedade mais inclusiva e colaborativa.  

---

## Integrantes  
- **Rodrigo Piloto Medeiros** – RA 10387326 
- **Vinícius Rampazi** – RA 10426499  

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
