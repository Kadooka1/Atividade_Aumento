📊 Sistema de Meritocracia

Sistema web simples para cadastro de colaboradores e cálculo automático de reajuste salarial baseado em cargo e histórico de faltas/atrasos.

📌 Funcionalidades

Cadastro de colaborador (nome, cargo, salário)

Registro de faltas e atrasos

Cálculo automático de aumento salarial

Bloqueio de reajuste em caso de faltas ou atrasos

Painel de histórico com resultado da avaliação

Interface dividida em formulário e resultado

🧮 Regras de Reajuste

O reajuste salarial depende do cargo selecionado:

Cargo	Percentual
Aprendiz	0%
Analista de TI	10%
Gerente de TI	15%
Diretor de TI	20%

Condição obrigatória:
👉 O colaborador deve ter 0 faltas e 0 atrasos para receber aumento.

Caso contrário, o reajuste é bloqueado e exibida uma mensagem ao usuário.

🖥️ Tecnologias Utilizadas

HTML5

CSS3

JavaScript (Vanilla)

📂 Estrutura do Projeto
/projeto-meritocracia
│
├── index.html   # Estrutura da aplicação + lógica JS
└── style.css    # Estilos visuais
🚀 Como Executar

Baixe os arquivos do projeto

Coloque index.html e style.css na mesma pasta

Abra o index.html no navegador

Não é necessário servidor ou instalação.

📸 Interface

O sistema possui duas áreas principais:

Formulário → Cadastro e dados do colaborador

Histórico → Resultado do cálculo de reajuste

🧠 Lógica do Sistema

A função avaliar():

Lê os dados do formulário

Verifica faltas e atrasos

Se estiverem zerados → calcula aumento

Caso contrário → bloqueia reajuste

Exibe o resultado no painel

📈 Exemplo de Resultado

Reajuste aprovado:

Reajuste Aprovado
Colaborador: João
Percentual aplicado: 15%
Valor do aumento: R$ 750,00
Novo salário: R$ 5750,00

Reajuste bloqueado:

Reajuste Bloqueado
Colaborador: João
Motivo: Histórico com 2 faltas e 1 atraso.
Procure o RH para orientação.
✨ Possíveis Melhorias Futuras

Salvar histórico de avaliações

Exportar resultados em PDF

Banco de dados de colaboradores

Login de RH

Dashboard com métricas