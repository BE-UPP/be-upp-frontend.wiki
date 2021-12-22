# Funcionamento do Sistema

No sistema, existem dois agentes principais: o paciente e o doutor/profissional. O projeto foi estruturado para atender as seguintes etapas:

1. Caso o doutor não tenha cadastro no portal do profissional, ele primeiro faz o registro para ter acesso.
2. Tendo um cadastro no portal do profissional. O doutor realiza o _login_ com suas credenciais.
    <figure>
        <img src="https://drive.google.com/uc?export=view&id=1Y83qxWtwV0XdKbQZ3nIGNTXfTiai8Xc_ " alt="Login do Profissional" width="600"/>
        <img src="https://drive.google.com/uc?export=view&id=1WgSKYT3jDKgJw-iepzaKO3rc9bNPLW2y " alt="Login do Profissional" width="600"/>
    </figure>

3. No portal do profissional. O doutor pode:

   - Cadastrar um novo paciente no sistema.
        <figure>
            <img src="https://drive.google.com/uc?export=view&id=18bBeOAlwwui_vP2NuOtFwRA_WCNL1_Bt" alt="Cadastrar Paciente" height="500"/>
        </figure>
   - Marcar uma nova consulta com um paciente registrado no sistema.
        <figure>
            <img src="https://drive.google.com/uc?export=view&id=13SQITGPFNeUEm0R63xk-KVxVfEQ-ypqE" alt="Registrar Consulta" height="500"/>
        </figure>
   - Visualizar as suas consultas marcadas.
        <figure>
            <img src="https://drive.google.com/uc?export=view&id=13exqb3yZIApz3vgoz4ErCp8FQsDSJx72" alt="Lista de Consultas" height="500"/>
        </figure>
   - Visualizar relatórios resultantes das consultas.
        <figure>
            <img src="https://drive.google.com/uc?export=view&id=1trcI5nw6m_7Zuir0ex7QRD3QIEbyHKhz" alt="Relatório" height="500"/>
        </figure>

4. Marcado uma consulta com um paciente, um _link_ é gerado para que o paciente possa ter acesso ao formulário pré-consulta (FPC).
5. O paciente acessa o _link_ gerado e preenche o formulário.
6. Preenchido o formulário, o doutor terá acesso a esses dados no portal do profissional por meio de um relatório.

# Estrutura do código

O primeiro componente renderizado pelo projeto é 
