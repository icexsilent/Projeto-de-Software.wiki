# Classes Candidatas – Cenário 1
* Voluntario (PF/PJ, dados pessoais, status)
* Endereco (residencial/comercial)
* PerfilVoluntario (habilidades, interesses, disponibilidade)
* Habilidade, Interesse (listas N:N)
* TermoAceite (data, versão, aceito)
* ValidacaoEmail (token, validade, status)
* DocumentoPJ (certidões, arquivos)
* RepresentanteLegal (nome, documento, e-mail)
* Afiliação (status: aguardando, aprovado, bloqueado, etc.)
* ContaAcesso (login, senha, ativo)
* Auditoria (logs do sistema)




### _**Como ficaria a tabela:**_

<img width="704" height="405" alt="image" src="https://github.com/user-attachments/assets/869a8a92-8c1f-4754-a350-e8671a77687d" />





# Classes Candidatas – Cenário 2
* RepresentanteRS (usuário avaliador)
* Candidato (referência ao voluntário pendente)
* AvaliacaoAfiliação (resultado, data, avaliador)
* Recomendacao (ONGs/campanhas sugeridas)
* ONG (dados cadastrais, área de atuação)
* Campanha (dados da ação, requisitos)
* GeracaoCredencial (login, senha temporária)
* NotificacaoEmail (template, status)
* FilaAprovacao (lista de espera para análise)
* RegraNegocio (RN1..RN5, para auditoria)
* LogAprovacao (ações e histórico do avaliador)

 ### **_Como ficaria a tabela:_**

<img width="684" height="304" alt="image" src="https://github.com/user-attachments/assets/ec1eec39-3170-4329-82be-ce7b80965836" />

