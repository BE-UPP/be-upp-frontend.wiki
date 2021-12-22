# Componentes

Os principais componentes presentes no projeto são:

- [App](https://github.com/BE-UPP/be-upp-frontend/blob/main/frontend/src/App.js): primeiro componente a ser renderizado. Contém a configuração de rotas da aplicação.
- [UserForm](https://github.com/BE-UPP/be-upp-frontend/blob/main/frontend/src/components/UserForm.jsx): realiza o controle da renderização do formulário pré-consulta respondido pelo paciente.
- [Login](https://github.com/BE-UPP/be-upp-frontend/blob/main/frontend/src/components/login/Login.jsx): renderiza a página de _login_ do profissional.
- [MainPage](https://github.com/BE-UPP/be-upp-frontend/blob/main/frontend/src/components/professional/MainPage.jsx): controla a renderização dos componentes do portal do profissional.

# Formulário Pré-Consulta

O formulário pré-consulta é aquele respondido pelo paciente. Para segurança, ele é construído dinamicamente a partir de um arquivo JSON, o modo como ele está estruturado se encontra na wiki da [Estrutura JSON formulário](https://github.com/BE-UPP/be-upp-frontend/wiki/Formul%C3%A1rio). No componente [UserForm](https://github.com/BE-UPP/be-upp-frontend/blob/main/frontend/src/components/UserForm.jsx), esse arquivo é requisitado por uma API, em seguida ele é lido e as informações mandadas ao componente [RenderElements](https://github.com/BE-UPP/be-upp-frontend/blob/main/frontend/src/renderQuestions/RenderElements.jsx), onde é renderizado os componentes de cada questão do formulário. Eles estão localizados na pasta [Elements](https://github.com/BE-UPP/be-upp-frontend/tree/main/frontend/src/renderQuestions/elements).

# Página do Profissional

Os componentes referentes a página do profissional estão na pasta [Professional](https://github.com/BE-UPP/be-upp-frontend/tree/main/frontend/src/components/professional). O [MainPage](https://github.com/BE-UPP/be-upp-frontend/blob/main/frontend/src/components/professional/MainPage.jsx) contém as rotas para renderização dos demais componentes. O [Sidebar](https://github.com/BE-UPP/be-upp-frontend/blob/main/frontend/src/components/professional/sidebar/Sidebar.jsx) e o [Header](https://github.com/BE-UPP/be-upp-frontend/blob/main/frontend/src/components/professional/header/Header.jsx) permitem a navegação do usuário pelo portal. Os componentes restantes são:

- [Appointment](https://github.com/BE-UPP/be-upp-frontend/blob/main/frontend/src/components/professional/appointment/Appointment.jsx): tela para marcar uma nova consulta com um paciente existente no sistema.
- [ListPatient](https://github.com/BE-UPP/be-upp-frontend/blob/main/frontend/src/components/professional/listPatient/ListPatient.jsx): tabela para listagem de consultas do médico.
- [RegisterPatient](https://github.com/BE-UPP/be-upp-frontend/blob/main/frontend/src/components/professional/registerPatient/RegisterPatient.jsx): tela para cadastro de novo paciente.
- [Report](https://github.com/BE-UPP/be-upp-frontend/blob/main/frontend/src/components/professional/report/Report.jsx): visualização dos relatórios construídos com base nas respostas do formulário.
- [SearchBar](https://github.com/BE-UPP/be-upp-frontend/blob/main/frontend/src/components/professional/searchBar/SearchBar.jsx): utilizado para procurar pacientes pelo nome na listagem de consultas e pacientes.

# Design

Em todo o projeto, utilizou-se a biblioteca do React Material-UI. Nos componentes do formulário pré-consulta, a estilização foi feita usando _inline styles_. Enquanto nos componentes da página do profissional, optou-se por CSS.
