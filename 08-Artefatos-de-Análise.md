# 08. Artefatos de Análise

Esta seção apresenta os artefatos gerados pela Análise: casos de uso (diagrama e descrição),
diagrama de classes de domínio, um diagrama de sequência e um processo em BPMN para cada caso de
uso, modelo de dados e diagramas de arquitetura no modelo C4. Os diagramas 1 a 21 e o 41 estão
escritos em Mermaid, renderizado nativamente pelo GitHub e versionado como texto junto à
documentação. Os processos em BPMN (diagramas 22 a 40) têm a fonte editável em
`assets/diagrams/bpmn/` (draw.io). O modelo físico de dados (diagrama 42) é gerado a partir da
fonte DBML em `assets/database/bios-database.dbml.txt`, e os diagramas C4 (43 e 44) têm a fonte
editável em `assets/diagrams/bios-c4-architecture.drawio`.

Os atores referenciados são os definidos no Quadro 2 (`04-Atores-e-Histórias-dos-Usuários.md`).

## 8.1 Diagrama de Casos de Uso

O diagrama 1 representa os casos de uso do sistema BIOS. O Administrador é uma especialização
do Usuário (mesma entidade, com papel `ADMIN`) e herda todos os seus casos de uso; o
Desenvolvedor Externo é um Usuário atuando via API.

<p align="center"><b>Diagrama 1 - Casos de Uso</b></p>

```mermaid
flowchart LR
    U((Usuário))
    A((Administrador))
    D((Desenvolvedor<br/>Externo))
    S((Sistema))
    F((Fontes<br/>Externas))

    A -->|especializa| U
    D -->|especializa| U

    subgraph BIOS
        UC01([UC01 Cadastrar Conta])
        UC02([UC02 Efetuar Login])
        UC03([UC03 Encerrar Sessão])
        UC04([UC04 Manter Senha])
        UC05([UC05 Manter Conta])
        UC06([UC06 Consultar Empresa])
        UC07([UC07 Visualizar Perfil Ambiental])
        UC08([UC08 Pesquisar Empresas])
        UC09([UC09 Exportar Lista XLSX])
        UC10([UC10 Consultar Evolução Setorial])
        UC11([UC11 Manter Chaves de API])
        UC12([UC12 Consultar Perfil via API])
        UC13([UC13 Manter Blacklist de Domínios])
        UC14([UC14 Ingerir Evidências])
        UC15([UC15 Calcular Índice e Confiança])
        UC16([UC16 Integrar com CRM — bônus])
        UC17([UC17 Renovar Sessão])
        UC18([UC18 Acompanhar Movimentações])
        UC19([UC19 Analisar Panorama de Dados])
    end

    U --- UC01 & UC02 & UC03 & UC04 & UC05 & UC17
    U --- UC06 & UC07 & UC08 & UC09 & UC10 & UC11 & UC18 & UC19
    D --- UC12 & UC16
    A --- UC13
    S --- UC14
    UC14 --- F
    UC06 --- F

    UC06 -.->|include| UC07
    UC14 -.->|include| UC15
    UC08 -.->|extend| UC09
    UC18 -.->|extend| UC07
    UC02 -.->|extend| UC18
```

O honeypot ([RF21]) e o bloqueio de IP não aparecem como casos de uso porque não atendem a
nenhum ator legítimo: são mecanismos de defesa, descritos em `06-Requisitos-Nao-Funcionais.md`
([NFSE07]) e no fluxo alternativo do UC02.

Como funciona o honeypot: as rotas isca imitam uma versão da API pública que não existe e ficam
fora da documentação, então só chega a elas quem varre caminhos. Elas respondem empresas
sintéticas (no máximo 10 por página, com CNPJ válido) e falham ou demoram numa parte das chamadas,
de propósito. Antes de responder, a chamada é registrada e o IP de quem chamou passa a ser
recusado em toda a API, sem prazo. O IP é o informado pelo proxy reverso declarado na
configuração, e endereços internos (proxy, monitoramento) nunca são bloqueados. Se o registro ou
a consulta do bloqueio falharem, as rotas reais seguem funcionando ([NFSE07]).

## 8.2 Descrição dos Casos de Uso

Esta seção descreve todos os casos de uso do diagrama 1.

<table>
    <tr>
        <td><b>Nome:</b> UC01 — Cadastrar Conta.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Permitir que uma pessoa crie uma conta e a ative por confirmação de e-mail. ([RF01], [RF22], [RF28], [RF18])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Usuário.</td>
        <td><b>Ator(es) Secundário(s):</b> Sistema.</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> A pessoa não deve possuir conta ativa com o mesmo e-mail.</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O usuário acessa a tela de cadastro e informa nome, e-mail e senha.</br>
		<br>2 - O sistema valida os dados e verifica se o domínio do e-mail consta na blacklist.</br>
		<br>3 - O sistema cria a conta com estado inativo e papel <code>USER</code>, criptografando os dados sensíveis.</br>
		<br>4 - O sistema envia e-mail transacional com link de confirmação.</br>
		<br>5 - O usuário acessa o link de confirmação.</br>
		<br>6 - O sistema valida o token e ativa a conta.</br>
		<br>7 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>2.1 - O domínio do e-mail consta na blacklist: o sistema recusa o cadastro com mensagem genérica e volta a 1.</br>
		<br>2.2 - O e-mail já está cadastrado: o sistema exibe a mesma mensagem genérica de sucesso, sem revelar a existência da conta, e não envia novo e-mail de confirmação.</br>
		<br>6.1 - O token está expirado ou já foi usado: o sistema exibe erro e oferece o reenvio do link.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Conta ativa, apta a efetuar login (UC02).</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - Contas não confirmadas não podem efetuar login.</br>
		<br>2 - O token de confirmação é de uso único e tem validade limitada (24 horas por padrão, configurável); solicitar um novo link invalida o anterior.</br>
		<br>3 - E-mail e endereço são armazenados com AES-256; a senha recebe duas camadas — hash bcrypt, cifrado em seguida com AES-256 ([NFSE03]).</br>
			<br>4 - A senha tem de 8 a 128 caracteres, com ao menos uma letra e um número; o nome tem de 2 a 100 caracteres.</br>
			<br>5 - O e-mail é normalizado (minúsculas, sem espaços nas bordas) antes da verificação de unicidade, de modo que variações de caixa não geram contas distintas.</br>
			<br>6 - A resposta do cadastro e a do reenvio do link são idênticas para um e-mail novo e para um já cadastrado, para que não sirvam de consulta de contas existentes. No cadastro, o hash da senha é calculado antes de se saber se o e-mail existe, o que iguala também o tempo de resposta; no reenvio, o tempo não é igualado, e a diferença (uma gravação e um enfileiramento) é um limite conhecido.</br></td></tr>
</table>

<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC02 — Efetuar Login.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Permitir autenticação e identificação de usuários. ([RF02], [RF19], [RF20], [RF18])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Usuário.</td>
        <td><b>Ator(es) Secundário(s):</b> Sistema.</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> O usuário deve possuir conta ativa (UC01).</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O usuário acessa a tela de login e informa e-mail e senha.</br>
		<br>2 - O sistema verifica se o IP e o usuário não estão bloqueados.</br>
		<br>3 - O sistema valida as credenciais e registra a tentativa (IP, data/hora, resultado).</br>
		<br>4 - O sistema abre uma nova família de sessão e emite um access token JWT de vida curta (com o <code>sid</code> da sessão) e um refresh token opaco de uso único, persistindo apenas o hash do refresh token.</br>
		<br>5 - Exibe a tela principal do sistema de acordo com o papel, que estende para UC18; havendo destino guardado (a rota que o usuário tentou abrir sem sessão), exibe esse destino.</br>
		<br>6 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>2.1 - IP ou usuário bloqueado: o sistema recusa a tentativa, informa que o acesso está temporariamente bloqueado e encerra o caso de uso.</br>
		<br>3.1 - Credenciais inválidas: o sistema registra a falha e exibe mensagem genérica de credenciais inválidas.</br>
		<br>3.2 - Quinta falha consecutiva: o sistema bloqueia IP e/ou usuário por 15 minutos e envia e-mail de alerta de login suspeito ao titular da conta.</br>
		<br>3.3 - Volta a 1.</br>
			<br>3.4 - A senha confere, mas o e-mail da conta ainda não foi confirmado: o sistema registra a tentativa, informa que é preciso confirmar o e-mail, oferece o reenvio do link (UC01, fluxo 6.1) e volta a 1.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Sessão ativa de acordo com o papel do usuário, renovável por UC17.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - Somente contas ativas podem se autenticar.</br>
		<br>2 - 5 tentativas consecutivas malsucedidas resultam em bloqueio de 15 minutos ([NFSE06]).</br>
		<br>3 - A mensagem de erro não distingue e-mail inexistente de senha incorreta.</br>
		<br>4 - Cada login corresponde a um dispositivo: abre uma família de sessão própria, independente das demais sessões do usuário.</br>
			<br>5 - A contagem de falhas consecutivas é feita por IP e por usuário, e o primeiro a chegar a 5 é bloqueado. Um login bem-sucedido zera a contagem, e o início de um bloqueio também: as falhas que o causaram não contam de novo. Tentativas recusadas por bloqueio ou por conta não confirmada não contam como falha de senha.</br>
			<br>6 - Enquanto durar o bloqueio, nem a senha correta permite o acesso, e a resposta informa o tempo restante.</br>
			<br>7 - O e-mail de alerta de login suspeito é enviado apenas quando o bloqueio é da conta; falhas contra e-mails sem conta bloqueiam apenas o IP.</br>
			<br>8 - Não distinguir e-mail inexistente de senha incorreta vale também para o tempo de resposta: sem conta, a senha é conferida contra um hash descartável.</br></td></tr>
</table>

<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC03 — Encerrar Sessão.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Permitir que o usuário encerre a sessão do dispositivo atual ou de todos os seus dispositivos. ([RF23])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Usuário.</td>
        <td><b>Ator(es) Secundário(s):</b> Não há.</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> O usuário deve estar com sessão ativa.</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O usuário seleciona a opção sair.</br>
		<br>2 - O sistema identifica a sessão atual pelo <code>sid</code> do access token e revoga toda a família de rotação dessa sessão (LOGOUT).</br>
		<br>3 - Exibe a tela de login.</br>
		<br>4 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>1.1 - Sair de todos os dispositivos: o sistema revoga todas as sessões ativas do usuário (LOGOUT_ALL_DEVICES). Vai para 3.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Nem o access token nem o refresh token das sessões encerradas são aceitos em qualquer requisição posterior.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - O access token é validado contra a sessão a cada requisição; a revogação tem efeito imediato, sem aguardar a expiração do token ([NFSE05]).</br>
		<br>2 - Encerrar a sessão de um dispositivo não afeta as sessões dos demais.</br>
			<br>3 - Encerrar a sessão de um dispositivo revoga toda a sua família de rotação (inclusive o refresh token vigente), de modo que nem o access token nem o refresh token continuam válidos; não há lista de tokens revogados.</br>
			<br>4 - Toda funcionalidade exige sessão ativa por padrão; apenas as de acesso anônimo (cadastro, confirmação de e-mail, login, renovação de sessão, recuperação de senha e health check) são públicas.</br>
			<br>5 - Requisições sem sessão válida — token ausente, adulterado, expirado ou de sessão encerrada — recebem a mesma resposta de não autenticado.</br></td></tr>
</table>

<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC04 — Manter Senha.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Permitir alterar a senha (autenticado) ou recuperá-la quando esquecida (não autenticado). ([RF24], [RF25], [RF18])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Usuário.</td>
        <td><b>Ator(es) Secundário(s):</b> Sistema.</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> O usuário deve possuir conta ativa.</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal (alteração):</b>
		<br>1 - O usuário autenticado acessa a opção alterar senha.</br>
		<br>2 - Informa a senha atual e a nova senha.</br>
		<br>3 - O sistema valida a senha atual e grava a nova.</br>
		<br>4 - O sistema revoga todas as sessões ativas do usuário.</br>
		<br>5 - Exibe a tela de login.</br>
		<br>6 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>1.1 - Recuperação: o usuário não autenticado informa o e-mail na tela de recuperação.</br>
		<br>1.2 - O sistema envia, se o e-mail existir, um link com token de uso único e validade limitada, exibindo sempre a mesma mensagem de confirmação.</br>
		<br>1.3 - O usuário acessa o link e informa a nova senha; o sistema valida o token, grava a senha e revoga as sessões ativas. Vai para 5.</br>
		<br>3.1 - Senha atual incorreta: o sistema exibe erro e volta a 2.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Nova senha em vigor e nenhuma sessão anterior ativa.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - O token de recuperação é de uso único e tem validade limitada (2 horas por padrão, configurável); solicitar um novo link invalida o anterior.</br>
		<br>2 - A tela de recuperação não revela se o e-mail informado está cadastrado.</br>
			<br>3 - A nova senha obedece à mesma política do cadastro (8 a 128 caracteres, com ao menos uma letra e um número) e, na alteração, deve ser diferente da atual.</br>
			<br>4 - Somente contas ativas recebem o link de recuperação; a conta ainda não confirmada precisa confirmar o e-mail (UC01).</br>
			<br>5 - A alteração e a recuperação revogam as sessões ativas de todos os dispositivos do usuário, inclusive a que originou o pedido; a nova senha é gravada antes da revogação, para que a senha antiga não possa abrir uma sessão nova no intervalo.</br>
			<br>6 - Uma nova senha inválida (política) não consome o link de recuperação; um link já usado, expirado ou de outra finalidade é recusado.</br>
			<br>7 - Ao gravar a nova senha, os campos cifrados da conta (e-mail e endereço) são migrados para a chave de criptografia ativa quando o documento ainda usa uma versão anterior, pois a conta registra uma única versão de chave.</br></td></tr>
</table>

<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC05 — Manter Conta.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Permitir que o usuário edite seus dados de conta ou exclua a própria conta. ([RF26], [RF27], [RF28], [RF38], [RF39])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Usuário.</td>
        <td><b>Ator(es) Secundário(s):</b> Sistema, Fontes Externas (ViaCEP).</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> O usuário deve estar com sessão ativa.</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal (edição):</b>
		<br>1 - O usuário acessa o painel de conta e edita nome e/ou endereço.</br>
		<br>2 - O sistema valida e grava os dados criptografados.</br>
		<br>3 - Exibe sucesso.</br>
		<br>4 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>1.1 - Alteração de e-mail: o sistema envia confirmação ao novo endereço e só efetiva a troca após a confirmação ([RF28]).</br>
		<br>1.2 - Exclusão: o usuário seleciona excluir conta e confirma com a senha.</br>
		<br>1.3 - O sistema remove os dados pessoais, revoga todas as chaves de API e encerra todas as sessões. Exibe a tela inicial e finaliza o caso de uso.</br>
		<br>1.4 - O usuário digita um CEP de 8 dígitos: o sistema preenche logradouro, bairro, UF e município, que continuam editáveis ([RF39]).</br>
		<br>1.5 - CEP não encontrado ou consulta sem resposta em até 3 segundos: o sistema avisa e libera o preenchimento manual, sem impedir a gravação.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Dados atualizados; ou, na exclusão, nenhum dado pessoal do titular mantido e nenhuma credencial (sessão ou chave) válida.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - A exclusão atende ao direito de eliminação do titular previsto na LGPD ([NFSE02]).</br>
		<br>2 - Registros de tentativa de login associados à conta excluída mantêm apenas IP e data/hora, desvinculados do titular.</br>
			<br>3 - O endereço é composto por CEP, logradouro, número, complemento (opcional), bairro, cidade e unidade da federação; é guardado serializado e cifrado com AES-256 ([NFSE03]), e pode ser removido da conta. O município é escolhido entre os da UF selecionada, que precisa vir antes ([RF38]).</br>
			<br>4 - A alteração de e-mail exige a senha atual. O link de confirmação é enviado ao novo endereço, tem as mesmas regras do link de confirmação de cadastro (uso único, 24 horas por padrão) e o e-mail atual vale até que ele seja aberto; pedir outra troca invalida o link anterior.</br>
			<br>5 - O novo e-mail é verificado contra a blacklist de domínios ([RF22]). Se ele já pertencer a outra conta, o pedido recebe a mesma resposta do sucesso e nada é enviado, para não revelar contas existentes; se passar a pertencer a outra conta antes da confirmação, a troca é recusada.</br>
			<br>6 - A exclusão exige a senha e remove a conta, as sessões, os tokens, as chaves de API, os bloqueios e os registros de e-mails enviados ao titular; não há remoção lógica. A sessão usada no pedido deixa de valer imediatamente.</br>
			<br>7 - Ao gravar qualquer campo cifrado, os demais campos cifrados da conta são migrados para a chave de criptografia ativa quando o documento ainda usa uma versão anterior (ver UC04, regra 7); o e-mail pendente de uma troca guarda a versão da chave que o cifrou.</br></td></tr>
</table>

<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC06 — Consultar Empresa.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Permitir localizar uma empresa por CNPJ ou por razão social/nome fantasia e exibir seus dados cadastrais. ([RF03], [RF04], [RF05], [RF06])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Usuário.</td>
        <td><b>Ator(es) Secundário(s):</b> Fontes Externas (Receita Federal via BrasilAPI/OpenCNPJ/Minha Receita, IBGE).</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> O usuário deve estar com sessão ativa.</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O usuário informa um CNPJ no campo de busca.</br>
		<br>2 - O sistema valida o formato e os dígitos verificadores do CNPJ.</br>
		<br>3 - O sistema busca o perfil em cache; se ausente ou vencido, consulta a BrasilAPI.</br>
		<br>4 - O sistema exibe razão social, situação cadastral, porte, endereço e CNAE principal e secundários com descrição.</br>
		<br>5 - Inclui UC07 (Visualizar Perfil Ambiental).</br>
		<br>6 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>1.1 - Busca por nome: o usuário informa razão social ou nome fantasia; o sistema lista as empresas da base local por aproximação; o usuário seleciona uma e vai para 4.</br>
		<br>2.1 - CNPJ inválido: o sistema exibe erro de validação e volta a 1.</br>
		<br>3.1 - BrasilAPI indisponível ou sem retorno: o sistema consulta o OpenCNPJ; persistindo a falha, consulta a Minha Receita (fallback final).</br>
		<br>3.2 - Os três provedores indisponíveis e sem cache: o sistema informa indisponibilidade temporária dos dados cadastrais.</br>
		<br>3.3 - CNPJ inexistente: o sistema informa que a empresa não foi encontrada.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Perfil cadastral da empresa exibido e armazenado em cache.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - Nenhum dado pessoal de sócios ou administradores é exibido ou armazenado ([INL02]).</br>
		<br>2 - A busca por nome opera apenas sobre empresas já presentes na base local, pois nenhuma das fontes cadastrais oferece busca por nome.</br>
		<br>3 - Consultas em cache devem responder em até 2 segundos ([NFDE02]).</br>
			<br>4 - A consulta não fala com os provedores cadastrais: ela publica um job na fila <code>company-profile</code> e aguarda, com prazo, o consumidor da fila percorrer a cadeia de fallback e gravar o perfil. O consumidor responde <code>FOUND</code>, <code>NOT_FOUND</code> (fluxo 3.3) ou <code>SOURCES_UNAVAILABLE</code> (fluxo 3.2).</br>
			<br>5 - A ordem de resolução é cache, banco e fila. Um cadastro guardado dentro da janela de validade da fonte que o respondeu (<code>data_sources.cache_ttl_seconds</code>) é servido sem nova consulta externa e volta ao cache.</br>
			<br>6 - Com os provedores indisponíveis, o cadastro guardado é servido mesmo vencido (degradação graciosa, [NFCO01]) e não volta ao cache; sem cadastro guardado, a resposta é de indisponibilidade temporária, distinta de "empresa não encontrada".</br>
			<br>7 - Consultas simultâneas do mesmo CNPJ, e as repetidas em até 60 segundos, compartilham um único job e o seu resultado, o que respeita o limite de requisições das fontes ([NFPD01]).</br>
			<br>8 - O CNPJ é validado pelo formato e pelos dígitos verificadores, e pode ser numérico ou alfanumérico (formato adotado pela Receita Federal a partir de julho de 2026); é normalizado (sem pontuação, em maiúsculas) antes de ser usado em cache, fila e banco.</br>
			<br>9 - Os provedores são consultados um por vez, na ordem de prioridade do catálogo de fontes (BrasilAPI, OpenCNPJ, Minha Receita); o seguinte só é consultado quando o anterior não serve, o que inclui "não encontrado", pois os espelhos da Receita se atualizam em ritmos diferentes. A empresa só é dada como não encontrada quando todos os provedores consultados dizem isso; se algum não pôde responder, a resposta é de indisponibilidade.</br>
			<br>10 - A descrição de cada atividade econômica (CNAE) é a oficial do IBGE, para a mesma atividade ter o mesmo texto qualquer que seja o provedor; sem ela, vale a do provedor.</br>
			<br>11 - A razão social e o nome fantasia de empresário individual e de MEI costumam trazer o CPF do titular ao lado do nome; o CPF (sequência de 11 dígitos) é mascarado antes de ser armazenado ou exibido ([INL02]).</br>
			<br>12 - A busca por nome casa por início de palavra: a empresa entra quando cada palavra digitada começa alguma palavra da razão social ou do nome fantasia, em qualquer ordem; caixa, acentos e pontuação são ignorados. O texto tem até 100 caracteres e precisa de ao menos uma palavra com 3 caracteres ou mais, para a busca não varrer a base inteira.</br>
			<br>13 - Os resultados vêm paginados, primeiro os que começam pela frase digitada e depois os demais, com desempate pela razão social e pelo CNPJ (paginação estável). A busca não chama provedor nem publica job; nenhum resultado é uma resposta válida, e não "empresa não encontrada". Como a razão social guardada já tem o CPF mascarado (regra 11), digitar um CPF não encontra o titular ([INL02]).</br>
			<br>14 - A situação cadastral é exibida em um conjunto fechado, o mesmo para qualquer provedor: ativa, suspensa, inapta, baixada ou nula, como na Receita Federal. Situação informada pelo provedor fora dessas cinco não impede a exibição do perfil nem se perde: aparece como não reconhecida, junto com o texto informado.</br></td></tr>
</table>

<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC07 — Visualizar Perfil Ambiental.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Exibir as evidências da empresa, seus gráficos e, para cada ODS (13 e 15), o índice de aderência, o nível de confiança e a explicação do score. ([RF35], [RF36], [RF07], [RF08], [RF09], [RF10], [RF11], [RF12])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Usuário.</td>
        <td><b>Ator(es) Secundário(s):</b> Fontes Externas (CGU, GHG Protocol).</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> Empresa localizada via UC06.</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O sistema confirma a existência de um perfil cadastral local para o CNPJ antes de ler evidências ou iniciar coletas. Sem perfil, responde 404 sem gravar nem publicar jobs. Com perfil, recupera as evidências da empresa: IBAMA a partir do índice local do lote diário; CEIS/CNEP e GHG Protocol a partir de persistência válida, cache ou consulta sob demanda. A leitura local e as solicitações CGU/GHG são iniciadas em paralelo; a CGU usa a fila ambiental e o GHG sua fila exclusiva, ambas com espera limitada. A rota de evidências limita a 20 consultas por minuto por IP, além do limite global.</br>
		<br>2 - O sistema exibe as evidências agrupadas por categoria, com fonte, estado, data de publicação, data de coleta, validade e link ou referência da fonte original. Na resposta consolidada, somente <code>CONFIRMED</code> traz sinal positivo/negativo; <code>NOT_FOUND</code>, <code>UNKNOWN</code> e <code>OUTDATED</code> trazem sinal nulo, sem alterar o histórico persistido.</br>
		<br>3 - O sistema exibe, para cada ODS, o índice de aderência e o nível de confiança, lado a lado e nunca combinados.</br>
		<br>4 - O usuário seleciona a explicação do score de um ODS.</br>
		<br>5 - O sistema lista as evidências que compuseram o índice, com peso e sinal (positivo/negativo).</br>
		<br>6 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>1.1 - CNPJ sem resposta no índice local do IBAMA: se há lote completo ainda válido, concluído ou reconfirmado sem alteração, o sistema confirma <code>NOT_FOUND</code> com a data e a validade desse lote, sem novo download. Sem lote válido, enfileira um job avulso para o CNPJ (UC14) na fila própria do IBAMA, sem aguardar a conclusão, e mantém <code>UNKNOWN</code> enquanto a coleta está pendente. Essa fila processa um download de dumps por vez e reaproveita os dumps baixados por alguns minutos, de modo que vários CNPJs distintos não façam um download cada nem atrasem as consultas à CGU. Respostas anteriores vencidas são preservadas como <code>OUTDATED</code> durante a atualização.</br>
		<br>1.2 - CGU ou GHG Protocol indisponível (ou timeout do serviço de fallback GHG): o sistema exibe as evidências das demais fontes. Sem credencial CGU configurada, a API continua disponível e CEIS/CNEP ficam <code>UNKNOWN</code> sem nova consulta externa; o health check informa a ausência sem retornar falha geral. Sem resposta anterior da fonte afetada, registra <code>UNKNOWN</code>; uma resposta anterior é preservada e passa a <code>OUTDATED</code> quando vence ([NFCO01]). CEIS e CNEP são tratados separadamente; falha em uma página não confirma ausência nem substitui a coleta anterior.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Perfil ambiental exibido com rastreabilidade até a fonte de cada evidência. A resposta informa o nome público da fonte e preserva seu identificador ou link original, inclusive o recurso oficial quando não há link individual. URLs informadas devem ser absolutas HTTPS e não carregar credenciais. Uma evidência sem identificador não vazio nem link válido não é exibida como confirmada: aparece como <code>UNKNOWN</code>, sem sinal, resumo ou detalhes confirmatórios, preservando o histórico e as datas no banco. Nenhum link é inventado. A resposta traz o cadastro, as evidências e os índices por ODS na mesma consulta.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - O sistema nunca afirma que a empresa "é" ou "não é" sustentável ([IND01]).</br>
		<br>2 - <code>UNKNOWN</code> nunca é apresentado nem pontuado como evidência negativa ([IND02]).</br>
		<br>3 - Sanções do CEIS/CNEP são exibidas como conduta administrativa, nunca como infração ambiental. A consulta lê todas as páginas antes de substituir o retrato da fonte para o CNPJ; resposta completa sem registros confirma <code>NOT_FOUND</code>, sem bônus no índice. Sanções ainda retornadas pela fonte com data final vencida são preservadas como registros históricos confirmados, com suas datas explícitas; isso não afirma vigência jurídica. O reaproveitamento do cache mantém a data e a validade da coleta original.</br>
		<br>4 - Os índices dos ODS 13 e 15 não são comparáveis entre si e não são combinados em índice geral.</br>
        <br>5 - O GHG é coletado somente pelo consumidor da fila própria <code>ghg-inventory</code>, com prazo do catálogo. O cadastro de organizações do portal é sincronizado uma vez por dia, em segundo plano, e a coleta de cada CNPJ o lê já sincronizado: não há chamada externa para localizar candidatos, e empresa sem organização no cadastro não faz nenhuma chamada. O nome cadastral localiza candidatos, mas apenas CNPJ exato e ano inventariado do relatório público confirmam a evidência positiva de publicação do inventário mais recente. Sem correspondência verificável, sem inventário ou em falha, o resultado é <code>UNKNOWN</code>, nunca <code>NOT_FOUND</code>; respostas anteriores são preservadas. Coleta válida é reutilizada sem renovar artificialmente suas datas. O ano do inventário não é data de publicação, que permanece nula quando ausente. Não são armazenados contatos nem texto integral do PDF ([INL02]).</br>
			<br>6 - O índice de um ODS ainda não calculado, ou cujo retrato guardado deixou de ser auditável, aparece como pendente, sem nenhum número, e nunca como nota baixa ([IND02]); o recálculo (UC15) o repõe. As evidências e os índices lidos ficam em cache por cinco minutos, apagados quando o índice da empresa é recalculado, e só se guarda perfil com todos os índices calculados.</br>
			<br>7 - A consulta do perfil completo, incluindo UC06, usa um orçamento único configurável (padrão 15 segundos). Ao esgotá-lo com cadastro disponível, responde com o retrato persistido e informa por fonte se houve coleta nesta consulta, se o dado veio da persistência, se a coleta está pendente ou se a fonte está indisponível; informa separadamente se o índice está pendente e sugere quando repetir. <code>NOT_FOUND</code> indica ausência confirmada pela fonte; <code>UNKNOWN</code> ou ausência de evidência não indicam isso. Jobs já publicados podem concluir depois da resposta. Sem cadastro obtido no prazo e sem cópia local, retorna indisponibilidade temporária.</br>
			<br>8 -A consulta só das evidências (sem cadastro nem índices) mostra o mesmo retrato do perfil completo: as duas leem as mesmas evidências em cache e, enquanto elas estão lá, nenhuma coleta nem recálculo é feito. A consulta das evidências só guarda o retrato depois de o recálculo do índice terminar, para que o índice exibido no perfil corresponda às evidências guardadas; o recálculo seguinte apaga o retrato das duas.</br>
			<br>9 - A evolução do índice aparece em degraus, por ODS, para cadastros com evidências datadas em dois anos ou mais. Cada degrau mostra a data e a evidência que o causou, sem número de variação nem comparação com outras empresas, e a tela informa que a série é reconstruída ([RF36], [IND03]).</br>
			<br>10 - Cadastro de empresário individual (natureza jurídica <code>2135</code>) não mostra a evolução, porque a curva ficaria ligada a uma pessoa. Cadastro com evidências em menos de dois anos também não. Nos dois casos, uma mensagem com ícone explica o motivo, e a linha do tempo de evidências continua disponível.</br>
			<br>11 - Tipo de infração, bioma e gravidade viram gráfico com duas categorias ou mais; com uma, aparecem como texto ([RF35]).</br></td></tr>
</table>

<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC08 — Pesquisar Empresas.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Permitir filtrar e ordenar empresas da base por critérios cadastrais e socioambientais. ([RF13], [RF14], [RF38])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Usuário.</td>
        <td><b>Ator(es) Secundário(s):</b> Não há.</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> O usuário deve estar com sessão ativa.</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O usuário acessa a tela de pesquisa.</br>
		<br>2 - Informa filtros de CNAE, UF e/ou município.</br>
		<br>3 - Seleciona um ODS, entre os que o sistema calcula, e, opcionalmente, índice mínimo e confiança mínima para esse ODS.</br>
		<br>4 - Escolhe a ordenação pelo índice do ODS selecionado (ascendente ou descendente).</br>
		<br>5 - O sistema exibe a lista paginada de empresas.</br>
		<br>6 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>3.1 - ODS que o sistema não calcula (inexistente ou desativado): o sistema recusa a pesquisa e informa os ODS disponíveis.</br>
		<br>5.1 - Nenhum resultado: o sistema informa que nenhuma empresa atende aos filtros.</br>
		<br>5.2 - O usuário seleciona exportar: estende para UC09.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Lista filtrada exibida.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - A pesquisa opera apenas sobre empresas já presentes em <code>company_profile</code>.</br>
		<br>2 - Filtros de índice, confiança e ordenação sempre se referem a um único ODS selecionado.</br>
			<br>3 - Os critérios (nome, UF, município, CNAE e ODS) são opcionais, mas ao menos um é exigido; os informados se somam, e a empresa precisa atender a todos. Índice mínimo e confiança mínima só existem com o ODS selecionado.</br>
			<br>4 - A UF é a sigla de uma das 27 unidades da federação. O município só pode ser escolhido depois da UF, entre os municípios dela ([RF38]), e a busca dentro da lista não distingue acento, caixa ou pontuação. O CNAE é um código de 2 a 7 dígitos (divisão, grupo, classe ou subclasse), casado como prefixo do CNAE principal ou de algum secundário.</br>
			<br>5 - Com um ODS selecionado, cada empresa da lista traz o índice e a confiança desse ODS, em campos separados e nulos quando o ODS ainda não foi calculado para ela. Empresa sem índice calculado no ODS não atende a índice mínimo, e sem confiança calculada não atende a confiança mínima.</br>
			<br>6 - A lista traz o resumo da empresa e o índice e a confiança do ODS selecionado, sem as contribuições que os explicam, que pertencem ao perfil (UC07).</br>
			<br>7 - A ordenação pelo índice do ODS selecionado pode ser ascendente ou descendente. Empresa sem índice calculado no ODS aparece sempre ao fim da lista, nos dois sentidos, porque ausência de índice não é o menor nem o maior índice ([IND02]). Entre índices iguais, vem primeiro a empresa de maior confiança, e o desempate final é o CNPJ. As empresas sem índice vêm depois de todas as que têm, em ordem de razão social e CNPJ. Sem ordenação escolhida, a lista segue a proximidade com o nome digitado e, depois, a razão social.</br>
			<br>8 - O ODS selecionável é um dos ODS ativos no cálculo de índices, que o sistema lista para a tela montar o seletor. Um ODS que o sistema não calcula é recusado, com a lista dos disponíveis, e não responde como se existisse: ausência de cálculo do ODS não é resultado da pesquisa ([IND02]). A mesma conferência vale para a exportação (UC09). ODS ativo em que a empresa ainda não tem índice continua válido, e a empresa aparece com índice e confiança nulos (regra 5).</br></td></tr>
</table>

<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC09 — Exportar Lista XLSX.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Permitir exportar a lista resultante de uma pesquisa em formato XLSX. ([RF15])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Usuário.</td>
        <td><b>Ator(es) Secundário(s):</b> Não há.</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> Pesquisa realizada via UC08 com ao menos um resultado.</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O usuário seleciona exportar na tela de resultados.</br>
		<br>2 - O sistema gera o arquivo com os mesmos filtros e ordenação aplicados.</br>
		<br>3 - O navegador inicia o download do arquivo.</br>
		<br>4 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b> Não há.</td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Arquivo XLSX entregue ao usuário.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - O arquivo contém dados cadastrais da pessoa jurídica e, em colunas separadas por ODS, índice e nível de confiança.</br>
		<br>2 - O arquivo não contém contato nem endereço de rua. A razão social de empresário individual pode conter o nome do titular, com o CPF mascarado ([INL02]).</br>
			<br>3 - O arquivo traz uma linha por empresa, na ordem da pesquisa, com os dados cadastrais e, para cada ODS ativo, o índice e a confiança em colunas separadas, e não só para o ODS selecionado na pesquisa. O que não foi calculado fica em branco, e nunca é preenchido com zero.</br>
			<br>4 - A exportação aplica os mesmos critérios e a mesma ordenação da pesquisa (UC08), sem paginação: o arquivo traz a lista inteira.</br>
			<br>5 - Se nenhuma empresa atende aos critérios, o arquivo não é gerado e o sistema informa que não há lista para exportar. Se a lista passa do teto de empresas por arquivo (5000 por padrão, configurável), o arquivo não é gerado e o sistema pede que os critérios sejam refinados.</br>
			<br>6 - Os textos do arquivo são gravados como texto: nenhum campo é interpretado como fórmula ao abrir a planilha.</br></td></tr>
</table>

<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC10 — Consultar Evolução Setorial.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Exibir a evolução do índice médio de cada ODS por setor (CNAE) ao longo do tempo. ([RF30]; prioridade Desejável)</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Usuário.</td>
        <td><b>Ator(es) Secundário(s):</b> Não há.</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> O usuário deve estar com sessão ativa; a série histórica de scores deve estar disponível (ver <code>15-Impacto-Ambiental.md</code>, seção 15.4).</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O usuário seleciona um CNAE e um ODS.</br>
		<br>2 - O sistema exibe o índice médio do setor por janela de tempo.</br>
		<br>3 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>2.1 - Histórico insuficiente: o sistema informa que ainda não há janelas suficientes para o setor.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Evolução setorial exibida.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - A evolução é sempre agregada por setor, nunca exibida por empresa individual ([IA05]).</br>
		<br>2 - O setor é a divisão (2 primeiros dígitos) do CNAE principal; o usuário pode informar a divisão, o grupo, a classe ou a subclasse.</br>
		<br>3 - A janela de tempo é o mês. Cada janela traz o índice médio das empresas do setor com índice, a confiança média de todas e quantas empresas foram consideradas.</br>
		<br>4 - Setor com menos empresas que o mínimo configurado (padrão: 5) tem as médias omitidas, para que nenhuma média revele o índice de uma empresa; as contagens continuam visíveis.</br>
		<br>5 - Há evolução a mostrar a partir de duas janelas; com menos, vale o fluxo alternativo 2.1.</br>
		<br>6 - Para a seleção do passo 1, o sistema lista os setores com ao menos uma janela registrada, cada um com a descrição oficial da divisão na CNAE 2.3 (IBGE, [RF06]); a divisão informada precisa existir na CNAE 2.3.</br></td></tr>
</table>

<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC11 — Manter Chaves de API.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Permitir que o usuário gere, liste e revogue suas próprias chaves de API. ([RF16])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Usuário (Desenvolvedor Externo).</td>
        <td><b>Ator(es) Secundário(s):</b> Não há.</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> O usuário deve estar com sessão ativa.</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O usuário acessa o painel de chaves de API.</br>
		<br>2 - Seleciona gerar nova chave e informa um nome de identificação.</br>
		<br>3 - O sistema gera a chave, armazena apenas seu hash e exibe o valor completo uma única vez.</br>
		<br>4 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>2.1 - Revogação: o usuário seleciona uma chave existente e confirma a revogação; o sistema a invalida imediatamente.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Chave ativa disponível para uso no UC12, ou chave revogada recusada em qualquer chamada.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - Chaves são armazenadas apenas como hash e nunca reexibidas após a geração ([NFSE01]).</br>
		<br>2 - A listagem exibe apenas nome, prefixo, data de criação e data do último uso.</br>
			<br>3 - A chave tem o formato <code>bios_&lt;identificador público de 8 caracteres&gt;_&lt;segredo de 256 bits&gt;</code>. O prefixo (<code>bios_</code> + identificador) é público e identifica a chave na listagem e na busca; do valor completo só se grava o hash SHA-256.</br>
			<br>4 - O nome de identificação tem de 2 a 60 caracteres, sem espaços nas pontas.</br>
			<br>5 - Cada usuário pode ter até 10 chaves ativas. Ao atingir o teto, a geração é recusada (<code>API_KEY_LIMIT_REACHED</code>) até que uma chave seja revogada.</br>
			<br>6 - A revogação é definitiva, vale imediatamente e só pode ser feita pelo dono da chave. Chave de outro usuário, inexistente, malformada ou já revogada recebe a mesma resposta de "não encontrada", para não revelar a existência de chaves alheias.</br>
			<br>7 - A chave revogada deixa de aparecer na listagem; o registro permanece, com a data da revogação, para auditoria.</br>
			<br>8 - Gerar, listar e revogar exigem sessão ativa: o painel de chaves não aceita chave de API como credencial.</br></td></tr>
</table>

<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC12 — Consultar Perfil via API.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Permitir que sistemas de terceiros consultem o perfil de uma empresa por meio da API pública documentada. ([RF17])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Desenvolvedor Externo.</td>
        <td><b>Ator(es) Secundário(s):</b> Fontes Externas.</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> O desenvolvedor deve possuir chave de API ativa (UC11).</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O sistema de terceiros envia requisição ao endpoint de perfil, com a chave de API no cabeçalho.</br>
		<br>2 - O sistema valida a chave e o limite de requisições.</br>
		<br>3 - O sistema executa a mesma lógica de UC06 e UC07, mas sem aguardar a coleta nas fontes externas: usa o que está guardado e válido e publica a atualização do que falta.</br>
		<br>4 - O sistema retorna o perfil em JSON: dados cadastrais, evidências e, por ODS, índice, confiança e explicação, com o que ainda está pendente indicado.</br>
		<br>5 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>2.1 - Chave inválida ou revogada: o sistema retorna HTTP 401.</br>
		<br>2.2 - Limite de requisições excedido: o sistema retorna HTTP 429.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Perfil entregue ao sistema de terceiros; data de último uso da chave atualizada.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - Endpoints documentados em OpenAPI/Swagger.</br>
		<br>2 - Rate limiting aplicado por chave ([NFSE04]).</br>
		<br>3 - A chave é enviada no cabeçalho <code>x-api-key</code>. Chave ausente, malformada, desconhecida, com segredo incorreto ou revogada recebe a mesma resposta HTTP 401, sem indicar o motivo; a revogação (UC11) vale a partir da chamada seguinte.</br>
		<br>4 - O limite de requisições é contado por chave, e a resposta HTTP 429 informa em <code>Retry-After</code> quando a chamada pode ser repetida. Tentativas com chaves inválidas também consomem o limite.</br>
		<br>5 - A data de último uso da chave tem precisão de 1 minuto: chamadas dentro desse intervalo não a atualizam de novo.</br>
		<br>6 - A sessão de usuário não substitui a chave de API nesta consulta, e a chave de API não substitui a sessão nas telas do painel.</br>
		<br>7 - A resposta é o perfil completo: os dados cadastrais na raiz, as evidências agrupadas por categoria e, por ODS, índice, confiança e explicação. A explicação vem embutida em cada ODS porque a API pública não expõe a consulta de explicação do painel.</br>
		<br>8 - A consulta pela API pública não espera as fontes externas nem o recálculo dos índices ([NFPD01], b). Serve o que está guardado e válido, publica a atualização do que falta e indica, na proveniência, o que está pendente e quando repetir a consulta; só o cadastro é aguardado, porque o perfil não existe sem ele. Assim, um integrador que consulta muitos CNPJs não prende conexões nem multiplica a espera nas fontes: a carga sobre elas é a dos jobs publicados, no limite de cada fonte (NFPD01, a) e no ritmo do limite por chave (NFSE04). O índice só é apresentado como atual quando é posterior à última coleta da empresa.</br></td></tr>
</table>

<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC13 — Manter Blacklist de Domínios.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Permitir ao administrador consultar, adicionar e remover domínios de e-mail bloqueados. ([RF22], [RF29])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Administrador.</td>
        <td><b>Ator(es) Secundário(s):</b> Não há.</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> O administrador deve estar com sessão ativa.</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O administrador acessa a tela de blacklist.</br>
		<br>2 - O sistema lista os domínios bloqueados.</br>
		<br>3 - O administrador informa um novo domínio e confirma.</br>
		<br>4 - O sistema valida o formato e grava o domínio, com efeito imediato.</br>
		<br>5 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>3.1 - Remoção: o administrador seleciona um domínio da lista e confirma a remoção.</br>
		<br>4.1 - Domínio inválido ou já cadastrado: o sistema exibe erro e volta a 3.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Blacklist atualizada sem necessidade de novo deploy.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - Somente usuários com papel <code>ADMIN</code> acessam este caso de uso.</br>
		<br>2 - A lista é inicializada a partir de seed JSON na criação do banco.</br>
		<br>3 - A alteração não afeta contas já existentes.</br>
		<br>4 - Remover um domínio é remoção lógica: ele deixa de bloquear na hora, e reincluí-lo restaura o mesmo registro, agora em nome do administrador que o reincluiu, em vez de duplicá-lo.</br>
		<br>5 - Sem sessão, o acesso é recusado como não autenticado; com sessão de usuário comum, como sem permissão. O domínio é gravado em minúsculas e sem @, e a lista é exibida em ordem alfabética, paginada.</br></td></tr>
</table>

<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC14 — Ingerir Evidências.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Coletar dados das fontes externas e transformá-los em evidências normalizadas por CNPJ. ([RF07], [RF08])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Sistema.</td>
        <td><b>Ator(es) Secundário(s):</b> Fontes Externas (IBAMA, CGU, GHG Protocol).</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> Job agendado diário disparado, ou job avulso enfileirado pelo UC07.</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O BullMQ dispara o job diário de ingestão do IBAMA.</br>
		<br>2 - O adapter <code>IbamaDataSource</code> baixa os dumps de autos de infração e termos de embargo.</br>
		<br>3 - O sistema grava os registros brutos em <code>evidence_raw</code>.</br>
		<br>4 - O sistema normaliza os registros por CNPJ, atribuindo fonte, categoria, ODS vinculado, estado e datas, e grava em <code>evidence_normalized</code>.</br>
		<br>5 - Inclui UC15 para cada CNPJ afetado.</br>
		<br>6 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>1.1 - Job avulso: lê integralmente os mesmos dois dumps oficiais, mantendo somente os achados do CNPJ solicitado. Após ambas as leituras terminarem sem erro, executa os passos 3 a 5 restritos a essa empresa; sem achados, confirma <code>NOT_FOUND</code>. Não encerra carga global nem remove evidências de outros CNPJs ou fontes.</br>
		<br>2.1 - Fonte indisponível: o BullMQ reexecuta o job com backoff; esgotadas as tentativas, mantém as evidências anteriores e as marca como <code>OUTDATED</code> quando vencida sua janela de validade.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Evidências normalizadas atualizadas e perfis afetados recalculados.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - Registros com documento de pessoa física (CPF) são descartados antes de qualquer persistência, inclusive na camada bruta ([INL02]).</br>
		<br>2 - Cada fonte é acessada exclusivamente por seu adapter ([NFPD02]) e respeitando seu rate limit ([NFPD01]).</br>
		<br>3 - O registro bruto é mantido para auditoria ([NFCO02]).</br>
		<br>4 - A coleta de uma fonte para uma empresa é um retrato: cada registro vira uma evidência <code>CONFIRMED</code> e o que a fonte deixou de listar é removido; fonte consultada sem registro gera <code>NOT_FOUND</code>; fonte que não respondeu gera <code>UNKNOWN</code> apenas quando não há coleta anterior que tenha respondido, e nunca apaga o que já se sabia. Repetir a coleta não duplica evidências ([RF08]).</br>
		<br>5 - A validade da evidência é a janela de cache da fonte no catálogo. Passada a validade, a evidência <code>CONFIRMED</code> ou <code>NOT_FOUND</code> é tratada como <code>OUTDATED</code> (estado derivado na leitura); <code>UNKNOWN</code> não envelhece e é reconsultada após uma janela curta (15 minutos).</br>
		<br>6 - A categoria e o ODS de cada evidência vêm do cadastro da fonte, e o sinal (positivo/negativo) vem da categoria: o normalizador não os escolhe.</br>
		<br>7 - Para decidir se um registro do IBAMA é de pessoa física, vale o documento, e não o rótulo de tipo de pessoa do dump: só um CNPJ válido entra, e CPF, documento ausente ou inválido são descartados e contados por motivo ([INL02]). O nome do autuado, os textos livres e as geometrias não são guardados: a empresa já é identificada pelo CNPJ.</br>
		<br>8 - Cada CSV tem seu cabeçalho validado mesmo sem linhas de dados; arquivo sem cabeçalho ou coluna obrigatória ausente faz a execução falhar, nunca confirma ausência. Cabeçalho válido sem registros representa um recurso vazio. O dump baixado é identificado por um resumo (SHA-256) do arquivo; o dump é lido em fluxo, e uma mudança de formato (coluna que sumiu, arquivo cortado) faz a execução falhar, e não ingerir dado incompleto. Resposta 404 ao baixar um dump é falha da fonte, nunca "sem registro".</br>
		<br>9 - Auto de infração ou termo de embargo cancelado, excluído ou substituído por outro não é evidência (uma infração anulada não conta para o índice, [IND01]); o embargo suspenso (desembargado) continua sendo evidência, marcado como tal. O que passa a ser anulado deixa de ser evidência na carga seguinte.</br>
		<br>10 - A carga diária do dump é em fluxo: cada registro é gravado ao chegar, em <code>evidence_raw</code> (uma vez por conteúdo; se o registro mudar na fonte, nasce uma nova versão) e em <code>evidence_normalized</code>. Ao final, só quando todos os recursos da fonte foram carregados, as evidências da fonte que a carga não renovou (registros que o órgão deixou de listar, empresas que saíram do dump) são removidas; uma carga que falha não remove nada.</br>
		<br>11 - O número público do documento do IBAMA se repete no dump; a evidência é identificada pelo identificador interno do órgão (e, nos documentos novos, que não o têm, pelo número), com o recurso à frente, para que registros diferentes não se sobrescrevam.</br>
		<br>12 - Cada execução do job é registrada em <code>ingestion_runs</code> (início, término, situação, contagens de registros lidos, gravados e descartados, e o motivo da falha). As repetições do mesmo job pelo BullMQ são uma execução só, e ela só passa a <code>FAILED</code> quando as tentativas se esgotam ou quando o erro não admite repetição (fonte desabilitada no catálogo); nas tentativas intermediárias segue <code>RUNNING</code>. Os descartes contados são os de pessoa física, sem documento, documento inválido e linha malformada, mais os registros anulados; no avulso incluem também os registros de outros CNPJs. A execução avulsa tem tipo <code>ON_DEMAND</code> e o CNPJ preenchido; seus downloads apontam a execução com trigger <code>ON_DEMAND_JOB</code>.</br>
		<br>13 - Os dois dumps (autos de infração e termos de embargo) são baixados antes de qualquer decisão, e o resumo da execução é um só, combinado dos dois: muda se qualquer um deles mudar. No lote diário, resumo igual ao da última execução agendada bem-sucedida encerra o job como <code>SKIPPED_UNCHANGED</code>, sem reprocessar, mas renova a validade das evidências da fonte (o dado foi reconfirmado agora): sem isso, um dump republicado durante um fim de semana as deixaria <code>OUTDATED</code> sem que nada tivesse mudado.</br>
		<br>14 - A carga só é encerrada (e o que o dump deixou de listar, removido) depois que os dois recursos foram carregados sem erro. Qualquer falha (fonte indisponível, dump fora do formato, banco) mantém as evidências anteriores, que envelhecem pela própria validade.</br>
		<br>15 - O lote diário tem política de repetição própria: 5 tentativas com backoff exponencial de base 5 minutos (5, 10, 20 e 40 minutos entre elas), porque a indisponibilidade típica das fontes oficiais dura horas. Os demais jobs da mesma fila (por CNPJ) mantêm a política curta, pois há quem espere a resposta.</br>
		<br>16 - O recálculo do índice dos CNPJs afetados (passo 5 do fluxo normal) é o gatilho de ingestão do UC15 e não faz parte do job de ingestão. O conjunto de afetados não é acumulado em memória: é uma consulta, pois toda evidência gravada por uma execução tem como data de coleta o início dela.</br>
		<br>17 - Ausência no índice só pode ser confirmada por lote agendado completo <code>SUCCEEDED</code> ou <code>SKIPPED_UNCHANGED</code> ainda válido; o sucesso de um avulso não comprova o índice inteiro. A consulta não renova a validade do lote. Quando o avulso é necessário, a publicação é deduplicada por CNPJ em janelas de 15 minutos, e <code>UNKNOWN</code> válido evita republicação nessa janela.</br>
		<br>18 - A gravação de um retrato por fonte e CNPJ só é aceita se sua data de coleta (<code>collected_at</code>) for igual ou posterior à última coleta aceita. Inclusão, atualização e remoção do retrato ocorrem juntas; um avulso que termina depois com dump mais antigo não pode substituir o lote mais novo, inclusive quando este não encontrou registros. O lote em fluxo preserva evidências avulsas mais recentes e a reconfirmação de dump completo também avança a referência temporal da fonte. A fila própria do IBAMA reduz disputas, mas a ordenação do dado é garantida na persistência.</br></td></tr>
</table>

<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC15 — Calcular Índice e Confiança.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Calcular, para cada ODS, o índice de aderência e o nível de confiança de uma empresa a partir de suas evidências normalizadas. ([RF10], [RF11], [RF12])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Sistema.</td>
        <td><b>Ator(es) Secundário(s):</b> Não há.</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> Evidências normalizadas da empresa atualizadas (UC14) ou consulta sob demanda concluída (UC07).</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O sistema carrega os ODS cadastrados na coleção <code>ods</code>.</br>
		<br>2 - Para cada ODS, seleciona as evidências vinculadas a ele.</br>
		<br>3 - Aplica a cada evidência o peso e o sinal definidos para sua categoria e estado.</br>
		<br>4 - Calcula o índice e, separadamente, o nível de confiança pela quantidade e qualidade das evidências.</br>
		<br>5 - Grava em <code>company_ods_scores</code> um documento por empresa e ODS, com a lista de contribuições usada na explicação do score.</br>
		<br>6 - Na mesma transação, compara o índice e as contribuições gravados antes com os novos e registra em <code>company_movements</code> a movimentação de cada ODS cujo índice mudou ([RF33]).</br>
		<br>7 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>2.1 - Nenhuma evidência conclusiva para o ODS: o índice é registrado como indisponível, com confiança mínima.</br>
		<br>6.1 - O índice do ODS não mudou, a versão das regras mudou ou a empresa não tem perfil cadastral: nenhuma movimentação é registrada nesse ODS.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Índices e níveis de confiança por ODS atualizados e explicáveis evidência a evidência.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - Pesos fixos no código na v1 (motor de regras configurável fora do MVP).</br>
		<br>2 - Evidências <code>UNKNOWN</code> não pontuam; reduzem apenas a confiança ([IND02]).</br>
		<br>3 - <code>CONDUTA_ADMINISTRATIVA</code> pontua no ODS 15 com peso inferior ao de <code>INFRACAO_AMBIENTAL</code> e apenas quando <code>CONFIRMED</code>.</br>
		<br>4 - Nenhum score existe sem evidência rastreável ([NFCO02]).</br>
		<br>5 - A movimentação tem um sentido: <code>INCREASED</code> (o índice subiu), <code>DECREASED</code> (desceu), <code>AVAILABLE</code> (passou a existir) ou <code>UNAVAILABLE</code> (deixou de existir). Mudança só na confiança não é movimentação.</br>
		<br>6 - A causa vem da comparação das contribuições: <code>EVIDENCE_ADDED</code> (entrou evidência), <code>EVIDENCE_REMOVED</code> (saiu evidência) ou <code>WEIGHT_CHANGED</code> (as mesmas evidências, com peso efetivo diferente). A categoria registrada é a da contribuição de maior efeito no índice; no empate, a da evidência de menor identificador.</br>
		<br>7 - Cada empresa guarda só a última movimentação de cada ODS, sem o índice anterior ([IND03]).</br>
		<br>8 - Uma varredura diária reconstrói a movimentação das empresas com perfil e índice que ainda não a têm, inclusive as que ganharam perfil depois do cálculo: a data é a do fato registrado pela evidência mais recente que pontua (a publicação ou, sem ela, o início da sanção no CEIS/CNEP ou o fim do ano do inventário no GHG, nunca a data de coleta, que só diz quando o BIOS leu o dado), a categoria é a dela, a causa é <code>EVIDENCE_ADDED</code> e o sentido vem do sinal dos pontos dela, ou é <code>AVAILABLE</code> quando ela é a única que pontua. Sem data do fato, ou só com data futura, nada é reconstruído. A varredura é idempotente e não altera movimentação já registrada.</br></td></tr>
</table>

<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC16 — Integrar com CRM (bônus — fora do MVP).</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Permitir que CRMs de terceiros importem o perfil ambiental dos cadastros com CNPJ das suas contas. ([RF31]; prioridade Desejável)</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Desenvolvedor Externo.</td>
        <td><b>Ator(es) Secundário(s):</b> Não há.</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> Chave de API ativa (UC11).</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O CRM envia uma lista de CNPJs de suas contas corporativas.</br>
		<br>2 - O sistema executa UC12 para cada CNPJ.</br>
		<br>3 - O sistema retorna os perfis em formato de importação de contas.</br>
		<br>4 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b> Os mesmos de UC12, que viram o estado de cada CNPJ, sem derrubar o lote.</td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Contas corporativas do CRM enriquecidas com dados ambientais.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b> Cada lote aceita até 20 CNPJs e tem limite próprio de requisições. Nenhum contato nem endereço de rua; a razão social de empresário individual pode conter o nome do titular, com o CPF mascarado ([INL02]).</td></tr>
</table>

<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC17 — Renovar Sessão.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Trocar um refresh token válido por um novo par de tokens, mantendo o usuário conectado sem novo login, com rotação de uso único e detecção de reuso. ([RF32], [RF18])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Usuário (pelo front-end, automaticamente ao expirar o access token).</td>
        <td><b>Ator(es) Secundário(s):</b> Sistema.</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> O usuário possui um refresh token emitido no login (UC02) ou em renovação anterior.</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O front-end detecta o access token expirado e envia o refresh token.</br>
		<br>2 - O sistema localiza o elo de sessão pelo hash do refresh token.</br>
		<br>3 - O sistema verifica que o elo não foi revogado nem expirou.</br>
		<br>4 - O sistema revoga o elo atual como ROTATED, de forma atômica e somente se ele ainda estiver ativo.</br>
		<br>5 - O sistema cria um novo elo na mesma família, com novo refresh token e nova expiração, e emite um novo access token.</br>
		<br>6 - O sistema registra no elo anterior a referência ao novo elo.</br>
		<br>7 - Retorna o novo par de tokens.</br>
		<br>8 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>2.1 - Refresh token desconhecido: o sistema responde 401 com mensagem genérica.</br>
		<br>3.1 - Elo já rotacionado (reuso): o sistema revoga todas as sessões ativas do usuário como REUSE_DETECTED, envia e-mail de alerta de login suspeito e responde 401 com a mesma mensagem genérica.</br>
		<br>3.2 - Elo revogado por outro motivo ou expirado: o sistema responde 401 com a mesma mensagem genérica, sem revogação em cascata.</br>
		<br>4.1 - O elo deixou de estar ativo entre a verificação e a revogação (renovação concorrente com o mesmo token): tratado como reuso. Vai para 3.1.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Na família da sessão, apenas o novo refresh token é aceito; o anterior não pode ser reutilizado.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - O refresh token é opaco (256 bits aleatórios), de uso único e armazenado apenas como hash SHA-256 ([NFSE05]).</br>
		<br>2 - Todas as falhas respondem com a mesma mensagem, sem revelar se o token é desconhecido, expirado, revogado ou reutilizado.</br>
		<br>3 - As durações são configuráveis por variável de ambiente: access token (padrão de 15 minutos, máximo de 60) e refresh token (padrão de 7 dias, renovado a cada rotação).</br>
		<br>4 - Elos rotacionados permanecem no banco até o fim da retenção de sessões, para que a detecção de reuso continue funcionando após a rotação.</br>
			<br>5 - O papel do usuário no novo access token é o vigente no momento da renovação, e não o do login; a renovação mantém o user-agent e o IP do pedido atual no novo elo.</br>
			<br>6 - O reuso de um refresh token revoga as sessões de todos os dispositivos do usuário, e não apenas a família do token reutilizado, pois não há como saber qual cópia do token está com o legítimo titular.</br>
			<br>7 - A renovação só é concedida a contas ativas; a conta não confirmada recebe a mesma resposta genérica das demais recusas.</br></td></tr>
</table>

<table>
    <tr>
        <td><b>Nome:</b> UC18 — Acompanhar Movimentações.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Exibir, na tela principal, as empresas cujo índice mudou mais recentemente, com o sentido e a causa de cada mudança. ([RF34], [RF33])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Usuário.</td>
        <td><b>Ator(es) Secundário(s):</b> Não há.</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> O usuário deve estar com sessão ativa.</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O usuário conclui o login (UC02) ou abre a tela principal.</br>
		<br>2 - O sistema lê a página de movimentações, da mais recente para a mais antiga.</br>
		<br>3 - O sistema exibe, para cada empresa, a identificação, a última movimentação de cada ODS e o índice e a confiança atuais.</br>
		<br>4 - O usuário navega pelas páginas ou seleciona uma empresa.</br>
		<br>5 - O sistema exibe o perfil ambiental da empresa selecionada (UC07).</br>
		<br>6 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>2.1 - Nenhuma movimentação registrada: o sistema informa que ainda não há movimentações e oferece a consulta e a pesquisa de empresas (UC06, UC08).</br>
		<br>2.2 - Falha ao ler as movimentações: o sistema informa a falha e oferece nova tentativa, sem bloquear a consulta e a pesquisa de empresas.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Lista de movimentações exibida.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - A lista opera apenas sobre empresas presentes em <code>company_profile</code>, uma vez cada uma, mesmo com movimentação em mais de um ODS.</br>
		<br>2 - A ordem é a data da movimentação mais recente da empresa, da mais nova para a mais antiga, com o CNPJ como desempate. Não há ordenação pelo sentido nem pelo tamanho da mudança ([IND03]).</br>
		<br>3 - A página tem 20 itens por padrão e 100 no máximo, no formato de paginação das demais listas.</br>
		<br>4 - O item traz o sentido, a causa, a categoria da evidência e a data, nunca o índice anterior, a variação ou uma série ([IND03]). O índice e a confiança exibidos são os atuais, em campos separados ([RF11]); ODS sem índice aparece como sem índice, e nunca como zero ([IND02]).</br>
		<br>5 - O texto é neutro: informa que o índice subiu ou desceu por causa de uma evidência, sem falar em melhora, piora ou sustentabilidade ([IND01], [IND03]).</br>
		<br>6 - <code>CONDUTA_ADMINISTRATIVA</code> não é rotulada como infração ambiental: a sanção do CEIS/CNEP aparece como sanção administrativa (HU18).</br>
		<br>7 - A lista não consulta fontes externas nem dispara recálculo: lê só o que já foi gravado ([NFDE03]).</br>
		<br>8 - A explicação da mudança fica no perfil da empresa (UC07, [RF12]); selecionar a empresa leva ao perfil, sem painel sobreposto.</br>
		<br>9 - A lista não traz contato nem endereço de rua; a razão social de empresário individual pode conter o nome do titular, com o CPF mascarado ([INL02]). A lista não é exposta por chave de API.</br>
		<br>10 - O usuário pode filtrar a lista pela categoria da evidência da movimentação (<code>INFRACAO_AMBIENTAL</code>, <code>CONDUTA_ADMINISTRATIVA</code> ou <code>EMISSAO_GEE</code>). Sem filtro, a lista permanece completa; com filtro, somente empresas com movimentação da categoria entram na lista e na contagem da paginação. A ordem continua pela data da movimentação mais recente da empresa e pelo CNPJ, sem filtro por sentido ([IND01], [IND03]).</br></td></tr>
</table>


<br></br>

<table>
    <tr>
        <td><b>Nome:</b> UC19 — Analisar Panorama de Dados.</td>
        <td colspan="2"><b>Objetivo/Descrição:</b> Exibir totais e gráficos do conjunto de empresas selecionado, para que o usuário analise a agenda ambiental sem ler registro a registro. ([RF37])</td>
    </tr>
    <tr>
        <td><b>Ator(es):</b> Usuário.</td>
        <td><b>Ator(es) Secundário(s):</b> Não há.</td>
    </tr>
    <tr>
        <td colspan="2"><b>Pré-condições:</b> O usuário deve estar com sessão ativa.</td>
    </tr>
	<tr>
        <td colspan="2"><b>Fluxo Normal:</b>
		<br>1 - O usuário aplica critérios na pesquisa (UC08).</br>
		<br>2 - O sistema exibe os totais e os gráficos do conjunto filtrado.</br>
		<br>3 - O usuário passa o ponteiro ou toca em um valor, e o sistema mostra a dica em frase.</br>
		<br>4 - Este caso de uso finaliza aqui.</br></td></tr>
	<tr>
        <td colspan="2"><b>Fluxos Alternativos:</b>
		<br>2.1 - Conjunto abaixo do mínimo: o sistema omite médias e faixas de índice e de confiança e mantém as contagens.</br>
		<br>2.2 - Dimensão sem dados: o card explica a ausência, com ícone, sem gráfico vazio.</br>
		<br>3.1 - Tabela: o usuário troca o gráfico pela tabela com os mesmos números.</br></td></tr>
	<tr>
        <td colspan="2"><b>Pós-condições:</b> Panorama exibido, sem alterar dados.</td></tr>
	<tr>
        <td colspan="2"><b>Regras de Negócio:</b>
		<br>1 - O panorama usa os mesmos critérios da pesquisa, e a tela principal mostra um resumo dos totais da base.</br>
		<br>2 - Nenhum gráfico lista ou ordena empresas por índice, multa ou número de evidências ([IND03]).</br>
		<br>3 - O mínimo de empresas é o mesmo do UC10, regra 4, para nenhuma média revelar o índice de uma empresa.</br>
		<br>4 - Índice e confiança ficam separados, e os ODS não se combinam (UC07, regra 4).</br>
		<br>5 - <code>UNKNOWN</code> e "nada encontrado" nunca aparecem como nota negativa nem positiva ([IND02]).</br>
		<br>6 - Cores não indicam bom ou ruim ([IND01]), e cada valor existe também em tabela ([NFIN01]).</br>
		<br>7 - Categorias pequenas são agrupadas em "Outros", e período sem valor fica ausente, nunca como zero.</br>
		<br>8 - A tela informa que os números se referem às empresas da base, que foi formada por empresas com registros.</br></td></tr>
</table>

<br></br>

## 8.3 Diagrama de Classes

O diagrama 2 representa as classes de domínio do BIOS. Enumerações e a interface de adapter
seguem as decisões de `14-Projeto-e-Arquitetura.md` (seções 3 e 4).

<p align="center"><b>Diagrama 2 - Classes de Domínio</b></p>

```mermaid
classDiagram
    direction LR

    class UserRole {
        <<enumeration>>
        USER
        ADMIN
    }
    class EvidenceState {
        <<enumeration>>
        CONFIRMED
        NOT_FOUND
        UNKNOWN
        OUTDATED
    }
    class EvidenceCategory {
        <<enumeration>>
        INFRACAO_AMBIENTAL
        CONDUTA_ADMINISTRATIVA
        EMISSAO_GEE
    }
    class EvidenceSource {
        <<enumeration>>
        IBAMA
        CGU_CEIS
        CGU_CNEP
        GHG_PROTOCOL
    }
    class TokenPurpose {
        <<enumeration>>
        EMAIL_CONFIRMATION
        EMAIL_CHANGE
        PASSWORD_RESET
    }
    class SessionRevocationReason {
        <<enumeration>>
        ROTATED
        LOGOUT
        LOGOUT_ALL_DEVICES
        PASSWORD_CHANGE
        PASSWORD_RESET
        REUSE_DETECTED
        ROLE_CHANGE
    }

    class User {
        +String id
        +String name
        +String emailEncrypted
        +String emailHash
        +String passwordHashEncrypted
        +String addressEncrypted
        +UserRole role
        +Boolean active
        +DateTime createdAt
    }
    class Session {
        +String id
        +String familyId
        +String refreshTokenHash
        +String replacedBySessionId
        +DateTime expiresAt
        +DateTime revokedAt
        +SessionRevocationReason revocationReason
    }
    class ApiKey {
        +String id
        +String name
        +String prefix
        +String keyHash
        +DateTime lastUsedAt
        +DateTime revokedAt
    }
    class OneTimeToken {
        +String id
        +TokenPurpose purpose
        +String tokenHash
        +DateTime expiresAt
        +DateTime usedAt
    }
    class LoginAttempt {
        +String id
        +String ip
        +Boolean success
        +DateTime attemptedAt
    }
    class BlockedEmailDomain {
        +String id
        +String domain
        +DateTime createdAt
    }
    class BlockedIp {
        +String id
        +String ip
        +String reason
        +DateTime blockedUntil
    }

    class Ods {
        +String id
        +Int number
        +String title
        +String description
    }
    class CompanyProfile {
        +String cnpj
        +String razaoSocial
        +String nomeFantasia
        +String situacaoCadastral
        +String porte
        +Address endereco
        +Cnae cnaePrincipal
        +Cnae[] cnaesSecundarios
        +DateTime updatedAt
        +String previousHash
    }
    class Cnae {
        +String code
        +String description
    }
    class OdsScore {
        +String cnpj
        +String odsId
        +Float indice
        +Float confianca
        +ScoreContribution[] contributions
        +DateTime calculatedAt
    }
    class ScoreContribution {
        +String evidenceId
        +Float peso
        +Int sinal
    }
    class CompanyMovement {
        +String cnpj
        +DateTime movedAt
        +OdsMovement[] odsMovements
    }
    class OdsMovement {
        +Int odsNumber
        +ScoreMovementDirection direction
        +ScoreMovementCause cause
        +EvidenceCategory evidenceCategory
        +DateTime movedAt
    }
    class EvidenceRaw {
        +String id
        +EvidenceSource source
        +Json payload
        +DateTime collectedAt
    }
    class EvidenceNormalized {
        +String id
        +String cnpj
        +EvidenceSource source
        +EvidenceCategory category
        +String odsId
        +EvidenceState state
        +String sourceReference
        +DateTime publishedAt
        +DateTime collectedAt
    }

    class DataSourceInterface {
        <<interface>>
        +fetchByCnpj(cnpj) EvidenceRaw[]
    }
    class ReceitaDataSource
    class IbamaDataSource
    class CguDataSource
    class GhgDataSource

    User "1" --> "*" Session
    Session "1" --> "0..1" Session : substituída por
    Session --> SessionRevocationReason
    User "1" --> "*" ApiKey
    User "1" --> "*" OneTimeToken
    User "0..1" <-- "*" LoginAttempt
    User --> UserRole

    CompanyProfile "1" --> "*" OdsScore
    CompanyProfile "1" *-- "1..*" Cnae
    OdsScore "1" *-- "*" ScoreContribution
    OdsScore "*" --> "1" Ods
    ScoreContribution "*" --> "1" EvidenceNormalized
    CompanyProfile "1" --> "0..1" CompanyMovement : cnpj
    CompanyMovement "1" *-- "1..*" OdsMovement
    OdsMovement "*" --> "1" Ods
    EvidenceNormalized "*" --> "1" CompanyProfile : cnpj
    EvidenceNormalized "*" --> "1" Ods
    EvidenceNormalized "*" --> "1" EvidenceRaw : origem
    EvidenceNormalized --> EvidenceState
    EvidenceNormalized --> EvidenceCategory

    DataSourceInterface <|.. ReceitaDataSource
    DataSourceInterface <|.. IbamaDataSource
    DataSourceInterface <|.. CguDataSource
    DataSourceInterface <|.. GhgDataSource
```

Observações de modelagem:

- **`passwordHashEncrypted`**: a senha recebe duas camadas — primeiro o hash bcrypt, depois
  a cifragem desse hash com AES-256 ([NFSE03]). Um vazamento do banco sem a chave de cifragem
  não expõe nem o hash, impedindo ataques de dicionário offline.
- **`emailHash`** é um índice cego (hash determinístico do e-mail normalizado): como o e-mail
  é armazenado com AES-256 ([NFSE03]), o hash permite localizar a conta no login e verificar
  unicidade sem decifrar a coleção inteira.
- **`OdsScore`** é persistido em coleção própria (`company_ods_scores`), um documento por
  empresa e ODS, para que filtro e ordenação por índice ([RF13], [RF14]) usem um único índice
  composto; **`ScoreContribution`** é embutido em `OdsScore`, e a lista de contribuições é a
  própria explicação do score ([RF12]). Detalhes na seção 8.5.
- **`CompanyMovement`** é uma projeção de leitura: um documento por empresa, com a última
  movimentação de cada ODS embutida em **`OdsMovement`**, sem índice anterior. Serve à lista da
  tela principal ([RF34]) sem varrer nem agrupar `company_ods_scores`. Detalhes em
  `14-Projeto-e-Arquitetura.md`, seção 4.4.
- **`ReceitaDataSource`** alimenta os dados cadastrais de `CompanyProfile`, não evidências;
  implementa a mesma interface por uniformidade de isolamento ([NFPD02]).

## 8.4 Diagramas de Sequência

Cada caso de uso tem um diagrama de sequência (diagramas 3 a 21), na ordem do diagrama 1. Os
diagramas mostram as rotas da API, as filas e as coleções envolvidas. O processo de cada caso
de uso, em BPMN, está na seção 8.5.

### 8.4.1 UC01 — Cadastrar Conta

<p align="center"><b>Diagrama 3 - Sequência: UC01 Cadastrar Conta</b></p>

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant FE as Front-end
    participant API as bios-core-api
    participant DB as MongoDB
    participant R as Redis (BullMQ)
    participant M as Servidor SMTP

    U->>FE: Informa nome, e-mail e senha
    FE->>API: POST /accounts
    API->>API: Valida os dados e normaliza o e-mail
    API->>DB: Confere o domínio na blacklist
    alt Domínio bloqueado
        API-->>FE: Recusa com mensagem genérica
    else Domínio aceito
        API->>API: Calcula o hash bcrypt da senha
        API->>DB: Busca a conta pelo índice cego do e-mail
        opt E-mail ainda não cadastrado
            API->>DB: Cria a conta inativa (USER), com e-mail e senha cifrados
            API->>DB: Grava o hash do token de confirmação (24 h)
            API->>R: Enfileira o e-mail de confirmação (email-dispatch)
            R->>M: Envia o link
        end
        API-->>FE: Mesma resposta para e-mail novo ou já cadastrado
    end
    FE-->>U: Pede que confira o e-mail
    U->>FE: Abre o link de confirmação
    FE->>API: POST /accounts/confirm-email (token)
    API->>DB: Busca o token pelo hash SHA-256
    alt Token válido
        API->>DB: Ativa a conta e marca o token como usado
        API-->>FE: Conta ativa
    else Token vencido ou já usado
        API-->>FE: Erro, com o reenvio oferecido (POST /accounts/resend-confirmation)
    end
```

### 8.4.2 UC02 — Efetuar Login

<p align="center"><b>Diagrama 4 - Sequência: UC02 Efetuar Login</b></p>

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant API as bios-core-api
    participant DB as MongoDB
    participant M as Servidor SMTP

    U->>API: POST /auth/login (e-mail, senha)
    API->>DB: Verifica bloqueio de IP/usuário
    alt Bloqueado
        API-->>U: 429 — acesso temporariamente bloqueado
    else Não bloqueado
        API->>DB: Busca usuário por emailHash
        API->>API: Decifra o hash da senha (AES-256) e compara (bcrypt)
        API->>DB: Registra tentativa (IP, data/hora, resultado)
        alt Credenciais válidas e e-mail confirmado
            API->>DB: Cria elo de sessão (nova família, hash do refresh token)
            API-->>U: 200 — access token (sid) + refresh token
        else Senha confere, mas o e-mail não foi confirmado
            API-->>U: Pede a confirmação do e-mail e oferece o reenvio
        else Credenciais inválidas
            opt 5ª falha consecutiva
                API->>DB: Bloqueia IP/usuário por 15 min
                API->>M: E-mail de alerta de login suspeito
            end
            API-->>U: 401 — credenciais inválidas
        end
    end
```

### 8.4.3 UC03 — Encerrar Sessão

<p align="center"><b>Diagrama 5 - Sequência: UC03 Encerrar Sessão</b></p>

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant FE as Front-end
    participant API as bios-core-api
    participant DB as MongoDB

    U->>FE: Seleciona sair
    alt Só este dispositivo
        FE->>API: POST /auth/logout (JWT)
        API->>DB: Revoga a família da sessão do sid (LOGOUT)
    else Todos os dispositivos
        FE->>API: POST /auth/logout-all (JWT)
        API->>DB: Revoga todas as sessões ativas do usuário (LOGOUT_ALL_DEVICES)
    end
    API-->>FE: Sessão encerrada
    FE->>FE: Descarta os tokens
    FE-->>U: Exibe o login
    Note over API,DB: Cada requisição seguinte confere o sid contra a sessão, e a sessão revogada é recusada como não autenticada
```

### 8.4.4 UC04 — Manter Senha

<p align="center"><b>Diagrama 6 - Sequência: UC04 Manter Senha</b></p>

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant FE as Front-end
    participant API as bios-core-api
    participant DB as MongoDB
    participant R as Redis (BullMQ)
    participant M as Servidor SMTP

    alt Alteração, com sessão
        U->>FE: Informa a senha atual e a nova
        FE->>API: POST /auth/change-password (JWT)
        API->>DB: Lê a conta e confere a senha atual
        alt Senha atual incorreta
            API-->>FE: Erro, e o usuário informa de novo
        else Senha atual confere
            API->>DB: Grava a nova senha e migra a chave de cifragem, se preciso
            API->>DB: Revoga as sessões de todos os dispositivos
            API-->>FE: Senha alterada
            FE-->>U: Exibe o login
        end
    else Recuperação, sem sessão
        U->>FE: Informa o e-mail
        FE->>API: POST /auth/forgot-password
        opt Conta ativa com esse e-mail
            API->>DB: Grava o hash do token (2 h), invalidando o anterior
            API->>R: Enfileira o e-mail com o link
            R->>M: Envia o link
        end
        API-->>FE: Mesma confirmação, exista ou não a conta
        U->>FE: Abre o link e informa a nova senha
        FE->>API: POST /auth/reset-password (token, nova senha)
        alt Token válido e senha na política
            API->>DB: Grava a nova senha e consome o token
            API->>DB: Revoga as sessões de todos os dispositivos
            API-->>FE: Senha redefinida
            FE-->>U: Exibe o login
        else Token vencido, usado ou de outra finalidade
            API-->>FE: Recusa o link
        end
    end
```

### 8.4.5 UC05 — Manter Conta

<p align="center"><b>Diagrama 7 - Sequência: UC05 Manter Conta</b></p>

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant FE as Front-end
    participant API as bios-core-api
    participant V as ViaCEP
    participant DB as MongoDB
    participant R as Redis (BullMQ)
    participant M as Servidor SMTP

    alt Editar nome e endereço
        U->>FE: Edita nome e endereço
        opt CEP com 8 dígitos
            FE->>API: GET /locations/postal-codes/{cep}
            API->>V: Consulta o CEP, com prazo de 3 s
            alt Endereço encontrado
                V-->>API: Endereço
                API-->>FE: Logradouro, bairro, UF e município
            else Não encontrado ou sem resposta
                API-->>FE: Endereço indisponível
                FE-->>U: Avisa e libera o preenchimento manual
            end
        end
        FE->>API: PATCH /accounts/me
        API->>DB: Valida e grava nome e endereço cifrado (AES-256)
        API-->>FE: Dados atualizados
    else Trocar o e-mail
        U->>FE: Informa o novo e-mail e a senha atual
        FE->>API: POST /accounts/me/email-change
        API->>DB: Confere a senha, a blacklist e se o e-mail é de outra conta
        opt E-mail livre
            API->>DB: Grava o e-mail pendente cifrado e o hash do token (24 h)
            API->>R: Enfileira o link para o novo e-mail
            R->>M: Envia o link
        end
        API-->>FE: Mesma resposta de sucesso
        U->>FE: Abre o link no novo e-mail
        FE->>API: POST /accounts/confirm-email-change
        API->>DB: Efetiva a troca, se o e-mail continua livre
        API-->>FE: E-mail trocado
    else Excluir a conta
        U->>FE: Confirma a exclusão com a senha
        FE->>API: DELETE /accounts/me
        API->>DB: Remove conta, sessões, tokens, chaves de API, bloqueios e e-mails enviados
        API->>DB: Desvincula as tentativas de login, que mantêm só IP e data
        API-->>FE: Conta excluída
        FE-->>U: Exibe a tela inicial
    end
```

### 8.4.6 UC06 — Consultar Empresa

Quem pede e quem atende os jobs de ingestão (consumidores de fila hospedados no próprio
`bios-core-api`) conversam exclusivamente via filas BullMQ (ver `14-Projeto-e-Arquitetura.md`,
seção 2). Quando a consulta exige resposta imediata, o core enfileira o job e aguarda sua
conclusão com prazo. Nos diagramas, os consumidores são separados por assunto, e não por processo.

<p align="center"><b>Diagrama 8 - Sequência: UC06 Consultar Empresa</b></p>

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant FE as Front-end
    participant API as bios-core-api
    participant R as Redis (cache + BullMQ)
    participant CNPJ as Consumidor company-profile
    participant P as BrasilAPI, OpenCNPJ, Minha Receita
    participant DB as MongoDB

    alt Busca por nome
        U->>FE: Informa razão social ou nome fantasia
        FE->>API: GET /companies?name=...
        API->>DB: Busca por início de palavra em company_profile
        API-->>FE: Empresas paginadas
        U->>FE: Seleciona uma empresa
    else Busca por CNPJ
        U->>FE: Informa o CNPJ
        FE->>FE: Valida formato e dígitos verificadores
    end
    FE->>API: GET /companies/{cnpj} (JWT)
    API->>R: Busca o cadastro em cache
    alt Cache válido
        R-->>API: Cadastro
    else Cache ausente
        API->>DB: Lê company_profile
        alt Dentro da janela de validade da fonte
            API->>R: Devolve o cadastro ao cache
        else Ausente ou vencido
            API->>R: Publica o job company-profile e aguarda com prazo
            R->>CNPJ: Entrega o job, compartilhado pelas consultas do mesmo CNPJ
            loop Provedores na ordem de prioridade, até um servir
                CNPJ->>P: Consulta o CNPJ
                P-->>CNPJ: Cadastro, não encontrado ou falha
            end
            CNPJ->>CNPJ: Descrição oficial do CNAE (IBGE) e máscara do CPF na razão social
            CNPJ->>DB: Grava company_profile, quando encontrado
            CNPJ-->>R: FOUND, NOT_FOUND ou SOURCES_UNAVAILABLE
            R-->>API: Resultado do job
        end
    end
    alt Cadastro obtido, ou guardado com os provedores indisponíveis
        API->>API: Inclui o UC07 (evidências e índices)
        API-->>FE: Perfil
        FE-->>U: Exibe o cadastro e o perfil ambiental
    else NOT_FOUND
        API-->>FE: Empresa não encontrada
    else Indisponível e sem cadastro guardado
        API-->>FE: Indisponibilidade temporária
    end
```

### 8.4.7 UC07 — Visualizar Perfil Ambiental

<p align="center"><b>Diagrama 9 - Sequência: UC07 Visualizar Perfil Ambiental</b></p>

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant FE as Front-end
    participant API as bios-core-api
    participant R as Redis (cache + BullMQ)
    participant AMB as Consumidor ambiental
    participant GHG as Consumidor GHG
    participant IBQ as Fila ibama-ingestion
    participant DB as MongoDB

    API->>DB: Confirma o perfil cadastral local
    alt Sem perfil
        API-->>FE: 404, sem gravar nem publicar jobs
    else Com perfil
        par Índice local do IBAMA
            API->>DB: Lê evidências locais válidas
            opt CNPJ sem resposta local do IBAMA
                alt Lote completo ainda válido
                    API->>DB: Registra NOT_FOUND com data e validade do lote
                else Sem lote completo válido
                    API->>DB: Preserva a resposta anterior ou registra UNKNOWN
                    API->>IBQ: Publica o job avulso (UC14), sem aguardar
                end
            end
        and Evidências CEIS/CNEP
            API->>DB: Reutiliza a coleta local válida
            opt Atualização necessária
                API->>R: Publica o job CGU e aguarda com prazo
                R->>AMB: Entrega o job
                AMB->>AMB: Consulta CEIS e CNEP, todas as páginas, isoladamente
                AMB->>DB: Substitui o retrato de cada cadastro
                AMB-->>R: Conclui o job
            end
        and Evidência GHG
            API->>R: Publica o job de inventário e aguarda com prazo
            R->>GHG: Entrega o job
            GHG->>DB: Grava a evidência de publicação do inventário, ou UNKNOWN
            GHG-->>R: Conclui o job
        end
        alt Orçamento da consulta esgotado (15 s)
            API-->>FE: Retrato guardado, com a proveniência de cada fonte e o índice pendente
        else Coletas concluídas no prazo
            API->>R: Publica o recálculo (UC15) e aguarda
            R-->>API: Índices recalculados
            API->>DB: Lê evidências, company_ods_scores e contribuições
            API->>R: Guarda o perfil em cache (5 min)
            API-->>FE: Evidências por categoria, índice e confiança por ODS
        end
        FE-->>U: Exibe evidências, índices e gráficos
        U->>FE: Seleciona a explicação de um ODS
        FE->>API: GET /companies/{cnpj}/scores/{ods}/explanation
        API->>DB: Lê as contribuições do índice
        API-->>FE: Evidências com peso e sinal
        FE-->>U: Exibe a explicação do score
    end
```

### 8.4.8 UC08 — Pesquisar Empresas

<p align="center"><b>Diagrama 10 - Sequência: UC08 Pesquisar Empresas</b></p>

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant FE as Front-end
    participant API as bios-core-api
    participant DB as MongoDB

    U->>FE: Abre a pesquisa
    FE->>API: GET /ods
    API-->>FE: ODS ativos no cálculo de índices
    U->>FE: Informa critérios, ODS, mínimos e ordenação
    FE->>API: GET /companies com os critérios
    alt Nenhum critério, ou ODS que o sistema não calcula
        API-->>FE: Recusa, com a lista de ODS disponíveis
    else Critérios válidos
        API->>DB: Filtra company_ods_scores pelo ODS (índice composto)
        API->>DB: Lê o resumo das empresas em company_profile
        API->>API: Ordena, com as empresas sem índice ao fim, e pagina
        API-->>FE: Página com índice e confiança do ODS, em campos separados
        alt Nenhum resultado
            FE-->>U: Informa que nenhuma empresa atende
        else Com resultados
            FE-->>U: Exibe a lista
            opt Exportar
                U->>FE: Seleciona exportar (UC09)
            end
        end
    end
```

### 8.4.9 UC09 — Exportar Lista XLSX

<p align="center"><b>Diagrama 11 - Sequência: UC09 Exportar Lista XLSX</b></p>

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant FE as Front-end
    participant API as bios-core-api
    participant DB as MongoDB

    U->>FE: Seleciona exportar
    FE->>API: GET /companies/export/xlsx com os critérios da pesquisa
    API->>DB: Conta as empresas que atendem
    alt Nenhuma
        API-->>FE: Não há lista para exportar
    else Acima do teto (5000 por padrão)
        API-->>FE: Pede critérios mais restritos
    else Até o teto
        API->>DB: Lê a lista inteira, na ordem da pesquisa
        API->>API: Monta o XLSX com índice e confiança de cada ODS ativo, texto gravado como texto
        API-->>FE: Arquivo XLSX
        FE-->>U: O navegador baixa o arquivo
    end
```

### 8.4.10 UC10 — Consultar Evolução Setorial

<p align="center"><b>Diagrama 12 - Sequência: UC10 Consultar Evolução Setorial</b></p>

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant FE as Front-end
    participant API as bios-core-api
    participant Q as Agendador BullMQ
    participant DB as MongoDB

    Q->>API: Job periódico aggregate-sector-scores
    API->>DB: Grava em sector_score_snapshots as médias por divisão CNAE, ODS e mês
    U->>FE: Abre a evolução setorial
    FE->>API: GET /sectors
    API-->>FE: Setores com janela registrada, com a descrição da CNAE 2.3
    U->>FE: Seleciona o setor e o ODS
    FE->>API: GET /sectors/{cnae}/evolution
    API->>DB: Lê as janelas do setor
    alt Menos de duas janelas
        API-->>FE: Histórico insuficiente
    else Duas janelas ou mais
        opt Setor abaixo do mínimo de empresas
            API->>API: Omite as médias e mantém as contagens
        end
        API-->>FE: Índice médio, confiança média e empresas por mês
        FE-->>U: Exibe a evolução do setor
    end
```

### 8.4.11 UC11 — Manter Chaves de API

<p align="center"><b>Diagrama 13 - Sequência: UC11 Manter Chaves de API</b></p>

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant FE as Front-end
    participant API as bios-core-api
    participant DB as MongoDB

    U->>FE: Abre o painel de chaves
    FE->>API: GET /api-keys (JWT)
    API-->>FE: Nome, prefixo, criação e último uso
    alt Gerar
        U->>FE: Informa o nome da chave
        FE->>API: POST /api-keys
        alt 10 chaves ativas
            API-->>FE: API_KEY_LIMIT_REACHED
        else Abaixo do teto
            API->>API: Gera bios_{id}_{segredo}
            API->>DB: Grava o prefixo e o hash SHA-256
            API-->>FE: Chave completa, exibida uma única vez
        end
    else Revogar
        U->>FE: Seleciona a chave e confirma
        FE->>API: DELETE /api-keys/{id}
        alt Chave ativa do próprio usuário
            API->>DB: Grava revoked_at
            API-->>FE: Chave revogada, sem efeito a partir da chamada seguinte
        else Alheia, inexistente ou já revogada
            API-->>FE: Não encontrada
        end
    end
```

### 8.4.12 UC12 — Consultar Perfil via API

<p align="center"><b>Diagrama 14 - Sequência: UC12 Consultar Perfil via API</b></p>

```mermaid
sequenceDiagram
    autonumber
    participant T as Sistema de terceiros
    participant API as bios-core-api
    participant R as Redis (BullMQ)
    participant DB as MongoDB

    T->>API: GET /v1/companies/{cnpj} (x-api-key)
    API->>DB: Localiza a chave pelo prefixo e confere o hash
    alt Chave ausente, inválida ou revogada
        API-->>T: 401, sem indicar o motivo
    else Limite da chave excedido
        API-->>T: 429 com Retry-After
    else Chave válida
        API->>DB: Atualiza o último uso (precisão de 1 min)
        API->>API: Obtém o cadastro como no UC06, aguardando só ele
        API->>DB: Lê evidências e índices guardados e válidos
        API->>R: Publica a atualização do que falta, sem aguardar
        API-->>T: Perfil em JSON, com o pendente indicado na proveniência
    end
```

### 8.4.13 UC13 — Manter Blacklist de Domínios

<p align="center"><b>Diagrama 15 - Sequência: UC13 Manter Blacklist de Domínios</b></p>

```mermaid
sequenceDiagram
    autonumber
    actor A as Administrador
    participant FE as Front-end
    participant API as bios-core-api
    participant DB as MongoDB

    A->>FE: Abre a blacklist
    FE->>API: GET /admin/blocked-email-domains (JWT)
    alt Sem sessão, ou sessão sem papel ADMIN
        API-->>FE: 401 ou 403
    else Sessão de ADMIN
        API->>DB: Lista os domínios ativos, em ordem alfabética
        API-->>FE: Página de domínios
        alt Adicionar
            A->>FE: Informa o domínio
            FE->>API: POST /admin/blocked-email-domains
            alt Formato inválido ou domínio já ativo
                API-->>FE: Erro de validação
            else Domínio válido
                API->>DB: Grava em minúsculas e sem arroba, ou restaura o removido
                API-->>FE: Domínio bloqueado na hora
            end
        else Remover
            A->>FE: Seleciona o domínio e confirma
            FE->>API: DELETE /admin/blocked-email-domains/{id}
            API->>DB: Grava deleted_at
            API-->>FE: Domínio deixa de bloquear na hora
        end
    end
```

### 8.4.14 UC14 — Ingerir Evidências

<p align="center"><b>Diagrama 16 - Sequência: UC14 Ingerir Evidências</b></p>

```mermaid
sequenceDiagram
    autonumber
    participant Q as BullMQ (job repetível)
    participant AMB as Consumidor ibama-ingestion
    participant IB as IBAMA — Dados Abertos
    participant DB as MongoDB

    Q->>AMB: Dispara job diário
    AMB->>IB: Baixa dumps (autos de infração, termos de embargo)
    alt Download concluído
        IB-->>AMB: CSV/JSON
        AMB->>DB: Compara o resumo dos dois dumps com o da última execução bem-sucedida
        alt Dumps idênticos
            AMB->>DB: Renova a validade das evidências da fonte
            AMB->>DB: Registra a execução como SKIPPED_UNCHANGED
        else Dumps alterados
            AMB->>AMB: Descarta registros de pessoa física (CPF)
            AMB->>DB: Grava registros em evidence_raw
            AMB->>AMB: Normaliza por CNPJ
            AMB->>DB: Upsert em evidence_normalized (categoria, ODS 15, estado)
            AMB->>DB: Remove o que o dump deixou de listar (só após os dois recursos)
            AMB->>DB: Registra a execução como SUCCEEDED
            loop Para cada CNPJ afetado
                AMB->>DB: Recalcula índice e confiança por ODS em company_ods_scores
            end
        end
        AMB-->>Q: Job concluído
    else Falha na fonte
        AMB-->>Q: Falha (as evidências anteriores são mantidas)
        Q->>Q: Reagenda com backoff (5 tentativas, base de 5 minutos)
        AMB->>DB: Na última tentativa, registra a execução como FAILED
    end
```

> O laço "para cada CNPJ afetado" é o gatilho de ingestão do UC15 e não faz parte do job de ingestão: o conjunto de afetados é uma consulta (evidências cuja data de coleta é o início da execução), derivada pelo recálculo por fila. O job avulso por CNPJ (UC07) lê os mesmos dois dumps e grava só os achados do CNPJ pedido.

### 8.4.15 UC15 — Calcular Índice e Confiança

<p align="center"><b>Diagrama 17 - Sequência: UC15 Calcular Índice e Confiança</b></p>

```mermaid
sequenceDiagram
    autonumber
    participant Q as Fila ods-scoring
    participant W as Consumidor ods-scoring
    participant DB as MongoDB
    participant R as Redis (cache)

    Q->>W: Recalcular os índices do CNPJ
    W->>DB: Carrega os ODS ativos
    W->>DB: Lê as evidências normalizadas e o perfil cadastral
    loop Para cada ODS
        alt Sem evidência conclusiva
            W->>W: Índice indisponível, com confiança mínima
        else Com evidências
            W->>W: Aplica peso e sinal por categoria e estado
            W->>W: Calcula o índice e, à parte, a confiança
        end
    end
    rect rgb(240, 245, 240)
        Note over W,DB: Transação
        W->>DB: Lê os índices gravados
        W->>DB: Substitui company_ods_scores, com as contribuições
        opt Índice mudou, mesma versão de regras, empresa com perfil
            W->>DB: Grava a movimentação do ODS (sentido, causa, categoria, data)
        end
    end
    W->>R: Apaga o perfil e as evidências da empresa em cache
    W-->>Q: Job concluído
```

> As empresas com perfil e índice que ainda não têm movimentação recebem uma reconstruída pela varredura diária (UC15, regra 8).

### 8.4.16 UC16 — Integrar com CRM

<p align="center"><b>Diagrama 18 - Sequência: UC16 Integrar com CRM</b></p>

```mermaid
sequenceDiagram
    autonumber
    participant C as CRM de terceiros
    participant API as bios-core-api

    C->>API: POST /v1/crm/companies (CNPJs, x-api-key)
    alt Chave inválida ou limite excedido
        API-->>C: 401 ou 429
    else Chave válida
        loop Para cada CNPJ
            API->>API: Consulta o perfil como no UC12
            API->>API: Registra o estado do CNPJ, sem derrubar o lote
        end
        API-->>C: Perfis no formato de importação de contas
        C->>C: Enriquece as contas corporativas
    end
```

### 8.4.17 UC17 — Renovar Sessão

<p align="center"><b>Diagrama 19 - Sequência: UC17 Renovar Sessão</b></p>

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário (front-end)
    participant API as bios-core-api
    participant DB as MongoDB
    participant M as Servidor SMTP

    U->>API: POST /auth/refresh (refresh token)
    API->>DB: Busca o elo pelo hash SHA-256 do refresh token
    alt Elo inexistente, expirado ou revogado sem rotação
        API-->>U: 401 — sessão inválida (mensagem genérica)
    else Elo já rotacionado (reuso)
        API->>DB: Revoga todas as sessões ativas do usuário (REUSE_DETECTED)
        API->>M: E-mail de alerta de login suspeito
        API-->>U: 401 — sessão inválida (mesma mensagem)
    else Elo ativo
        API->>DB: Revoga o elo como ROTATED (atômico, somente se ainda ativo)
        API->>DB: Cria novo elo na mesma família (novo hash, nova expiração)
        API->>DB: Registra replaced_by_session_id no elo anterior
        API-->>U: 200 — novo access token + novo refresh token
    end
```

### 8.4.18 UC18 — Acompanhar Movimentações

<p align="center"><b>Diagrama 20 - Sequência: UC18 Acompanhar Movimentações</b></p>

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant FE as Front-end
    participant API as bios-core-api
    participant DB as MongoDB

    U->>FE: Conclui o login ou abre a tela principal
    FE->>API: GET /companies/movements?page=1 (categoria opcional)
    API->>DB: Lê a página por data, pelo índice de company_movements
    alt Falha na leitura
        API-->>FE: Erro
        FE-->>U: Informa a falha e oferece nova tentativa
    else Nenhuma movimentação
        API-->>FE: Lista vazia
        FE-->>U: Oferece a consulta e a pesquisa de empresas
    else Com movimentações
        API->>DB: Lê identificação e índices atuais das empresas da página
        API-->>FE: 200 — empresas, movimentação por ODS e paginação
        FE-->>U: Exibe sentido, causa, categoria e data por ODS
        opt Seleciona uma empresa
            U->>FE: Abre o perfil ambiental (UC07)
        end
    end
```

> A lista lê duas vezes, sempre limitada ao tamanho da página, e não consulta fontes externas nem dispara recálculo.

### 8.4.19 UC19 — Analisar Panorama de Dados

<p align="center"><b>Diagrama 21 - Sequência: UC19 Analisar Panorama de Dados</b></p>

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant FE as Front-end
    participant API as bios-core-api
    participant DB as MongoDB

    U->>FE: Aplica os critérios da pesquisa (UC08)
    FE->>API: GET /companies/analytics com os critérios
    API->>DB: Agrega totais e distribuições do conjunto
    opt Conjunto abaixo do mínimo de empresas
        API->>API: Omite médias e faixas de índice e de confiança
    end
    API-->>FE: Totais e séries por dimensão
    loop Para cada card
        alt Dimensão com dados
            FE-->>U: Gráfico, sem cor de bom ou ruim
        else Dimensão sem dados
            FE-->>U: O card explica a ausência, com ícone
        end
    end
    U->>FE: Passa o ponteiro ou escolhe a tabela
    FE-->>U: Dica em frase, ou tabela com os mesmos números
```

## 8.5 Processos em BPMN

Os diagramas 22 a 40 representam o processo de cada caso de uso em BPMN 2.0. A fonte editável de
cada um está em `assets/diagrams/bpmn/` (draw.io), e a imagem exportada, em
`assets/diagrams/bpmn/images/` (SVG).

Convenções usadas nos diagramas:

- **Pool BIOS:** uma raia por participante (ator, front-end, `bios-core-api` e consumidores de fila).
- **Pools externos:** caixas fechadas (servidor SMTP, ViaCEP, provedores cadastrais e fontes de
  evidência), ligadas por fluxo de mensagem tracejado.
- **Eventos:** início simples, de tempo (agendamento) ou de mensagem (job recebido); o fim com raio
  indica erro ou recusa.
- **Gateways:** `X` é decisão exclusiva e `+` é execução em paralelo.
- **Atividade com borda grossa:** chamada a outro caso de uso.

| Caso de uso | Sequência | BPMN | Fonte |
| --- | --- | --- | --- |
| UC01 — Cadastrar Conta | [Diagrama 3](#841-uc01--cadastrar-conta) | [Diagrama 22](#851-uc01--cadastrar-conta) | [`UC01-cadastrar-conta.drawio`](assets/diagrams/bpmn/UC01-cadastrar-conta.drawio) |
| UC02 — Efetuar Login | [Diagrama 4](#842-uc02--efetuar-login) | [Diagrama 23](#852-uc02--efetuar-login) | [`UC02-efetuar-login.drawio`](assets/diagrams/bpmn/UC02-efetuar-login.drawio) |
| UC03 — Encerrar Sessão | [Diagrama 5](#843-uc03--encerrar-sessão) | [Diagrama 24](#853-uc03--encerrar-sessão) | [`UC03-encerrar-sessao.drawio`](assets/diagrams/bpmn/UC03-encerrar-sessao.drawio) |
| UC04 — Manter Senha | [Diagrama 6](#844-uc04--manter-senha) | [Diagrama 25](#854-uc04--manter-senha) | [`UC04-manter-senha.drawio`](assets/diagrams/bpmn/UC04-manter-senha.drawio) |
| UC05 — Manter Conta | [Diagrama 7](#845-uc05--manter-conta) | [Diagrama 26](#855-uc05--manter-conta) | [`UC05-manter-conta.drawio`](assets/diagrams/bpmn/UC05-manter-conta.drawio) |
| UC06 — Consultar Empresa | [Diagrama 8](#846-uc06--consultar-empresa) | [Diagrama 27](#856-uc06--consultar-empresa) | [`UC06-consultar-empresa.drawio`](assets/diagrams/bpmn/UC06-consultar-empresa.drawio) |
| UC07 — Visualizar Perfil Ambiental | [Diagrama 9](#847-uc07--visualizar-perfil-ambiental) | [Diagrama 28](#857-uc07--visualizar-perfil-ambiental) | [`UC07-visualizar-perfil-ambiental.drawio`](assets/diagrams/bpmn/UC07-visualizar-perfil-ambiental.drawio) |
| UC08 — Pesquisar Empresas | [Diagrama 10](#848-uc08--pesquisar-empresas) | [Diagrama 29](#858-uc08--pesquisar-empresas) | [`UC08-pesquisar-empresas.drawio`](assets/diagrams/bpmn/UC08-pesquisar-empresas.drawio) |
| UC09 — Exportar Lista XLSX | [Diagrama 11](#849-uc09--exportar-lista-xlsx) | [Diagrama 30](#859-uc09--exportar-lista-xlsx) | [`UC09-exportar-lista-xlsx.drawio`](assets/diagrams/bpmn/UC09-exportar-lista-xlsx.drawio) |
| UC10 — Consultar Evolução Setorial | [Diagrama 12](#8410-uc10--consultar-evolução-setorial) | [Diagrama 31](#8510-uc10--consultar-evolução-setorial) | [`UC10-consultar-evolucao-setorial.drawio`](assets/diagrams/bpmn/UC10-consultar-evolucao-setorial.drawio) |
| UC11 — Manter Chaves de API | [Diagrama 13](#8411-uc11--manter-chaves-de-api) | [Diagrama 32](#8511-uc11--manter-chaves-de-api) | [`UC11-manter-chaves-de-api.drawio`](assets/diagrams/bpmn/UC11-manter-chaves-de-api.drawio) |
| UC12 — Consultar Perfil via API | [Diagrama 14](#8412-uc12--consultar-perfil-via-api) | [Diagrama 33](#8512-uc12--consultar-perfil-via-api) | [`UC12-consultar-perfil-via-api.drawio`](assets/diagrams/bpmn/UC12-consultar-perfil-via-api.drawio) |
| UC13 — Manter Blacklist de Domínios | [Diagrama 15](#8413-uc13--manter-blacklist-de-domínios) | [Diagrama 34](#8513-uc13--manter-blacklist-de-domínios) | [`UC13-manter-blacklist-de-dominios.drawio`](assets/diagrams/bpmn/UC13-manter-blacklist-de-dominios.drawio) |
| UC14 — Ingerir Evidências | [Diagrama 16](#8414-uc14--ingerir-evidências) | [Diagrama 35](#8514-uc14--ingerir-evidências) | [`UC14-ingerir-evidencias.drawio`](assets/diagrams/bpmn/UC14-ingerir-evidencias.drawio) |
| UC15 — Calcular Índice e Confiança | [Diagrama 17](#8415-uc15--calcular-índice-e-confiança) | [Diagrama 36](#8515-uc15--calcular-índice-e-confiança) | [`UC15-calcular-indice-e-confianca.drawio`](assets/diagrams/bpmn/UC15-calcular-indice-e-confianca.drawio) |
| UC16 — Integrar com CRM | [Diagrama 18](#8416-uc16--integrar-com-crm) | [Diagrama 37](#8516-uc16--integrar-com-crm) | [`UC16-integrar-com-crm.drawio`](assets/diagrams/bpmn/UC16-integrar-com-crm.drawio) |
| UC17 — Renovar Sessão | [Diagrama 19](#8417-uc17--renovar-sessão) | [Diagrama 38](#8517-uc17--renovar-sessão) | [`UC17-renovar-sessao.drawio`](assets/diagrams/bpmn/UC17-renovar-sessao.drawio) |
| UC18 — Acompanhar Movimentações | [Diagrama 20](#8418-uc18--acompanhar-movimentações) | [Diagrama 39](#8518-uc18--acompanhar-movimentações) | [`UC18-acompanhar-movimentacoes.drawio`](assets/diagrams/bpmn/UC18-acompanhar-movimentacoes.drawio) |
| UC19 — Analisar Panorama de Dados | [Diagrama 21](#8419-uc19--analisar-panorama-de-dados) | [Diagrama 40](#8519-uc19--analisar-panorama-de-dados) | [`UC19-analisar-panorama-de-dados.drawio`](assets/diagrams/bpmn/UC19-analisar-panorama-de-dados.drawio) |

### 8.5.1 UC01 — Cadastrar Conta

<p align="center"><b>Diagrama 22 - BPMN: UC01 Cadastrar Conta</b></p>

<div align="center">

![Processo BPMN do UC01 — Cadastrar Conta](assets/diagrams/bpmn/images/UC01-cadastrar-conta.svg)

</div>

Fonte editável: [`UC01-cadastrar-conta.drawio`](assets/diagrams/bpmn/UC01-cadastrar-conta.drawio).

### 8.5.2 UC02 — Efetuar Login

<p align="center"><b>Diagrama 23 - BPMN: UC02 Efetuar Login</b></p>

<div align="center">

![Processo BPMN do UC02 — Efetuar Login](assets/diagrams/bpmn/images/UC02-efetuar-login.svg)

</div>

Fonte editável: [`UC02-efetuar-login.drawio`](assets/diagrams/bpmn/UC02-efetuar-login.drawio).

### 8.5.3 UC03 — Encerrar Sessão

<p align="center"><b>Diagrama 24 - BPMN: UC03 Encerrar Sessão</b></p>

<div align="center">

![Processo BPMN do UC03 — Encerrar Sessão](assets/diagrams/bpmn/images/UC03-encerrar-sessao.svg)

</div>

Fonte editável: [`UC03-encerrar-sessao.drawio`](assets/diagrams/bpmn/UC03-encerrar-sessao.drawio).

### 8.5.4 UC04 — Manter Senha

<p align="center"><b>Diagrama 25 - BPMN: UC04 Manter Senha</b></p>

<div align="center">

![Processo BPMN do UC04 — Manter Senha](assets/diagrams/bpmn/images/UC04-manter-senha.svg)

</div>

Fonte editável: [`UC04-manter-senha.drawio`](assets/diagrams/bpmn/UC04-manter-senha.drawio).

### 8.5.5 UC05 — Manter Conta

<p align="center"><b>Diagrama 26 - BPMN: UC05 Manter Conta</b></p>

<div align="center">

![Processo BPMN do UC05 — Manter Conta](assets/diagrams/bpmn/images/UC05-manter-conta.svg)

</div>

Fonte editável: [`UC05-manter-conta.drawio`](assets/diagrams/bpmn/UC05-manter-conta.drawio).

### 8.5.6 UC06 — Consultar Empresa

<p align="center"><b>Diagrama 27 - BPMN: UC06 Consultar Empresa</b></p>

<div align="center">

![Processo BPMN do UC06 — Consultar Empresa](assets/diagrams/bpmn/images/UC06-consultar-empresa.svg)

</div>

Fonte editável: [`UC06-consultar-empresa.drawio`](assets/diagrams/bpmn/UC06-consultar-empresa.drawio).

### 8.5.7 UC07 — Visualizar Perfil Ambiental

<p align="center"><b>Diagrama 28 - BPMN: UC07 Visualizar Perfil Ambiental</b></p>

<div align="center">

![Processo BPMN do UC07 — Visualizar Perfil Ambiental](assets/diagrams/bpmn/images/UC07-visualizar-perfil-ambiental.svg)

</div>

Fonte editável: [`UC07-visualizar-perfil-ambiental.drawio`](assets/diagrams/bpmn/UC07-visualizar-perfil-ambiental.drawio).

### 8.5.8 UC08 — Pesquisar Empresas

<p align="center"><b>Diagrama 29 - BPMN: UC08 Pesquisar Empresas</b></p>

<div align="center">

![Processo BPMN do UC08 — Pesquisar Empresas](assets/diagrams/bpmn/images/UC08-pesquisar-empresas.svg)

</div>

Fonte editável: [`UC08-pesquisar-empresas.drawio`](assets/diagrams/bpmn/UC08-pesquisar-empresas.drawio).

### 8.5.9 UC09 — Exportar Lista XLSX

<p align="center"><b>Diagrama 30 - BPMN: UC09 Exportar Lista XLSX</b></p>

<div align="center">

![Processo BPMN do UC09 — Exportar Lista XLSX](assets/diagrams/bpmn/images/UC09-exportar-lista-xlsx.svg)

</div>

Fonte editável: [`UC09-exportar-lista-xlsx.drawio`](assets/diagrams/bpmn/UC09-exportar-lista-xlsx.drawio).

### 8.5.10 UC10 — Consultar Evolução Setorial

<p align="center"><b>Diagrama 31 - BPMN: UC10 Consultar Evolução Setorial</b></p>

<div align="center">

![Processo BPMN do UC10 — Consultar Evolução Setorial](assets/diagrams/bpmn/images/UC10-consultar-evolucao-setorial.svg)

</div>

Fonte editável: [`UC10-consultar-evolucao-setorial.drawio`](assets/diagrams/bpmn/UC10-consultar-evolucao-setorial.drawio).

### 8.5.11 UC11 — Manter Chaves de API

<p align="center"><b>Diagrama 32 - BPMN: UC11 Manter Chaves de API</b></p>

<div align="center">

![Processo BPMN do UC11 — Manter Chaves de API](assets/diagrams/bpmn/images/UC11-manter-chaves-de-api.svg)

</div>

Fonte editável: [`UC11-manter-chaves-de-api.drawio`](assets/diagrams/bpmn/UC11-manter-chaves-de-api.drawio).

### 8.5.12 UC12 — Consultar Perfil via API

<p align="center"><b>Diagrama 33 - BPMN: UC12 Consultar Perfil via API</b></p>

<div align="center">

![Processo BPMN do UC12 — Consultar Perfil via API](assets/diagrams/bpmn/images/UC12-consultar-perfil-via-api.svg)

</div>

Fonte editável: [`UC12-consultar-perfil-via-api.drawio`](assets/diagrams/bpmn/UC12-consultar-perfil-via-api.drawio).

### 8.5.13 UC13 — Manter Blacklist de Domínios

<p align="center"><b>Diagrama 34 - BPMN: UC13 Manter Blacklist de Domínios</b></p>

<div align="center">

![Processo BPMN do UC13 — Manter Blacklist de Domínios](assets/diagrams/bpmn/images/UC13-manter-blacklist-de-dominios.svg)

</div>

Fonte editável: [`UC13-manter-blacklist-de-dominios.drawio`](assets/diagrams/bpmn/UC13-manter-blacklist-de-dominios.drawio).

### 8.5.14 UC14 — Ingerir Evidências

<p align="center"><b>Diagrama 35 - BPMN: UC14 Ingerir Evidências</b></p>

<div align="center">

![Processo BPMN do UC14 — Ingerir Evidências](assets/diagrams/bpmn/images/UC14-ingerir-evidencias.svg)

</div>

Fonte editável: [`UC14-ingerir-evidencias.drawio`](assets/diagrams/bpmn/UC14-ingerir-evidencias.drawio).

### 8.5.15 UC15 — Calcular Índice e Confiança

<p align="center"><b>Diagrama 36 - BPMN: UC15 Calcular Índice e Confiança</b></p>

<div align="center">

![Processo BPMN do UC15 — Calcular Índice e Confiança](assets/diagrams/bpmn/images/UC15-calcular-indice-e-confianca.svg)

</div>

Fonte editável: [`UC15-calcular-indice-e-confianca.drawio`](assets/diagrams/bpmn/UC15-calcular-indice-e-confianca.drawio).

### 8.5.16 UC16 — Integrar com CRM

<p align="center"><b>Diagrama 37 - BPMN: UC16 Integrar com CRM</b></p>

<div align="center">

![Processo BPMN do UC16 — Integrar com CRM](assets/diagrams/bpmn/images/UC16-integrar-com-crm.svg)

</div>

Fonte editável: [`UC16-integrar-com-crm.drawio`](assets/diagrams/bpmn/UC16-integrar-com-crm.drawio).

### 8.5.17 UC17 — Renovar Sessão

<p align="center"><b>Diagrama 38 - BPMN: UC17 Renovar Sessão</b></p>

<div align="center">

![Processo BPMN do UC17 — Renovar Sessão](assets/diagrams/bpmn/images/UC17-renovar-sessao.svg)

</div>

Fonte editável: [`UC17-renovar-sessao.drawio`](assets/diagrams/bpmn/UC17-renovar-sessao.drawio).

### 8.5.18 UC18 — Acompanhar Movimentações

<p align="center"><b>Diagrama 39 - BPMN: UC18 Acompanhar Movimentações</b></p>

<div align="center">

![Processo BPMN do UC18 — Acompanhar Movimentações](assets/diagrams/bpmn/images/UC18-acompanhar-movimentacoes.svg)

</div>

Fonte editável: [`UC18-acompanhar-movimentacoes.drawio`](assets/diagrams/bpmn/UC18-acompanhar-movimentacoes.drawio).

### 8.5.19 UC19 — Analisar Panorama de Dados

<p align="center"><b>Diagrama 40 - BPMN: UC19 Analisar Panorama de Dados</b></p>

<div align="center">

![Processo BPMN do UC19 — Analisar Panorama de Dados](assets/diagrams/bpmn/images/UC19-analisar-panorama-de-dados.svg)

</div>

Fonte editável: [`UC19-analisar-panorama-de-dados.drawio`](assets/diagrams/bpmn/UC19-analisar-panorama-de-dados.drawio).

## 8.6 Modelo de Dados

O modelo de dados do BIOS é apresentado em dois níveis. O modelo entidade-relacionamento
(diagrama 41) mostra as entidades, as chaves e a cardinalidade de cada relacionamento. O modelo
físico (diagrama 42) é gerado a partir da fonte DBML `assets/database/bios-database.dbml.txt`,
referência única para coleções, campos, enumerações, índices e relações, espelhada nos schemas
Prisma de cada módulo do `bios-core-api`.

Por se tratar de banco orientado a documentos, as relações são referências lógicas por
identificador, sem integridade referencial imposta pelo banco. As coleções estão organizadas
em seis grupos:

| Grupo | Coleções | Finalidade |
| --- | --- | --- |
| Identidade e acesso | `users`, `user_tokens`, `user_sessions`, `api_keys` | Contas, tokens de uso único, sessões JWT revogáveis e chaves de API. |
| Segurança e auditoria | `login_attempts`, `access_blocks`, `honeypot_hits`, `blocked_email_domains`, `email_dispatch_logs` | Tentativas de login, bloqueios de IP/usuário, honeypot, blacklist de domínios e auditoria de e-mails. |
| Catálogos | `ods`, `data_sources`, `ibge_states`, `ibge_cities` | ODS de referência, fontes externas e UFs e municípios do IBGE, todos populados por carga inicial. |
| Ingestão | `ingestion_runs`, `data_source_request_logs` | Execuções de jobs e log de cada chamada às fontes externas. |
| Evidências e perfis | `evidence_raw`, `evidence_collection_clocks`, `evidence_normalized`, `company_profile`, `company_removals` | As três camadas de dados (bruto → normalizado → agregado), o relógio de coleta por fonte e os CNPJs retirados a pedido do titular. |
| Índices | `company_ods_scores`, `company_movements`, `sector_score_snapshots` | Índice e confiança por empresa e ODS; última movimentação por empresa; agregados setoriais para a evolução por setor. |

### 8.6.1 Modelo Entidade-Relacionamento

O diagrama 41 usa a notação pé de galinha. Cada entidade corresponde a uma coleção e mostra
apenas a chave primária (PK), as chaves estrangeiras (FK), as chaves únicas (UK) e alguns
atributos que a identificam; a lista completa de campos está no modelo físico.

- **Linha contínua:** relação declarada nos schemas Prisma, por identificador.
- **Linha tracejada:** ligação lógica, sem relação declarada. Pode ser pelo CNPJ, por um
  código do IBGE ou por um subdocumento embutido: as contribuições do índice
  (`contributions`) apontam para as evidências, e cada movimentação (`ods_movements`), para
  o seu ODS.

<p align="center"><b>Diagrama 41 - Modelo Entidade-Relacionamento</b></p>

```mermaid
erDiagram
    users ||--o{ user_tokens : "recebe"
    users ||--o{ user_sessions : "abre"
    user_sessions |o..o| user_sessions : "é substituída por"
    users ||--o{ api_keys : "gera"
    users |o--o{ login_attempts : "tenta"
    users |o--o{ access_blocks : "sofre"
    users |o--o{ blocked_email_domains : "cadastra"
    users |o--o{ email_dispatch_logs : "recebe"

    ibge_states ||..|{ ibge_cities : "contém"
    ibge_cities |o..o{ company_profile : "localiza"

    ods |o--o{ data_sources : "classifica"
    data_sources ||--o{ ingestion_runs : "executa"
    data_sources ||--o{ data_source_request_logs : "registra"
    ingestion_runs |o--o{ data_source_request_logs : "origina"
    data_sources ||--o{ evidence_raw : "fornece"
    ingestion_runs |o--o{ evidence_raw : "coleta"

    evidence_raw |o--o{ evidence_normalized : "é normalizada em"
    data_sources ||--o{ evidence_normalized : "origina"
    ods ||--o{ evidence_normalized : "enquadra"
    company_profile |o..o{ evidence_normalized : "possui"
    data_sources ||--o{ company_profile : "atualiza"

    company_profile |o..o{ company_ods_scores : "é pontuada em"
    ods ||--o{ company_ods_scores : "mede"
    company_ods_scores |o..o{ evidence_normalized : "é explicado por"
    company_profile ||..o| company_movements : "movimenta"
    company_movements }o..|{ ods : "muda em"
    ods ||--o{ sector_score_snapshots : "agrega"

    users {
        objectid id_user PK
        string email_hash UK "índice cego do e-mail"
        string user_name
        enum role "USER, ADMIN"
        boolean is_active
    }
    user_tokens {
        objectid id_user_token PK
        objectid user_id FK
        enum purpose
        string token_hash UK
        timestamp expires_at
    }
    user_sessions {
        objectid id_user_session PK
        objectid user_id FK
        objectid replaced_by_session_id FK
        string family_id
        string refresh_token_hash UK
        timestamp revoked_at
    }
    api_keys {
        objectid id_api_key PK
        objectid user_id FK
        string key_prefix UK
        string key_hash UK
        timestamp revoked_at
    }
    login_attempts {
        objectid id_login_attempt PK
        objectid user_id FK "nulo sem conta"
        string ip
        boolean was_successful
    }
    access_blocks {
        objectid id_access_block PK
        objectid user_id FK "quando escopo USER"
        enum scope "IP, USER"
        string ip
        timestamp blocked_until
    }
    honeypot_hits {
        objectid id_honeypot_hit PK
        string ip
        string endpoint
    }
    blocked_email_domains {
        objectid id_blocked_email_domain PK
        objectid created_by_user_id FK
        string domain UK
        enum origin
    }
    email_dispatch_logs {
        objectid id_email_dispatch_log PK
        objectid user_id FK
        enum template
        enum status
    }
    ods {
        objectid id_ods PK
        int ods_number UK "13, 15"
        string title
    }
    ibge_states {
        int id_ibge_state PK "código IBGE"
        string acronym UK
        string name
    }
    ibge_cities {
        int id_ibge_city PK "código IBGE"
        int ibge_state_id FK
        string name
    }
    data_sources {
        objectid id_data_source PK
        objectid ods_id FK
        string slug UK
        enum role "cadastral, CNAE, CEP ou evidência"
        int fallback_priority
    }
    ingestion_runs {
        objectid id_ingestion_run PK
        objectid data_source_id FK
        enum run_type
        enum status
    }
    data_source_request_logs {
        objectid id_data_source_request_log PK
        objectid data_source_id FK
        objectid ingestion_run_id FK
        enum outcome
    }
    evidence_raw {
        objectid id_evidence_raw PK
        objectid data_source_id FK
        objectid ingestion_run_id FK
        string payload_hash UK "único por fonte"
        json payload
    }
    evidence_collection_clocks {
        objectid id_evidence_collection_clock PK
        string scope_key UK "fonte e CNPJ"
        timestamp collected_at
    }
    evidence_normalized {
        objectid id_evidence PK
        string evidence_key UK
        string cnpj FK
        objectid data_source_id FK
        objectid evidence_raw_id FK
        objectid ods_id FK
        enum category
        enum state
    }
    company_profile {
        objectid id_company_profile PK
        string cnpj UK
        objectid cadastral_source_id FK
        string legal_name
        string city_ibge_code FK "em address, embutido"
        string main_cnae "CNAE principal, embutido"
    }
    company_removals {
        objectid id_company_removal PK
        string cnpj UK
        timestamp removed_at
    }
    company_ods_scores {
        objectid id_company_ods_score PK
        string cnpj FK
        objectid ods_id FK
        double score_value
        double confidence_value
        json contributions "evidências que compõem o índice"
    }
    company_movements {
        objectid id_company_movement PK
        string cnpj UK, FK
        timestamp moved_at
        json ods_movements "última mudança por ODS"
    }
    sector_score_snapshots {
        objectid id_sector_score_snapshot PK
        objectid ods_id FK
        string cnae_division
        timestamp window_start
        double average_score
    }
```

Leitura do diagrama:

- **Conta e dependentes.** Tokens, sessões e chaves de API pertencem a exatamente um usuário e
  são removidos com a conta (UC05), assim como os bloqueios de usuário; os bloqueios de IP não
  têm usuário. Tentativas de login, domínios bloqueados e e-mails enviados guardam o usuário
  quando há um, e ficam sem ele depois da exclusão.
- **Rotação de sessão.** O autorrelacionamento de `user_sessions` liga cada elo da família ao
  elo que o substituiu na renovação ([RF32]).
- **Da fonte ao índice.** Uma fonte executa ingestões, que produzem registros brutos; cada
  registro bruto vira evidências normalizadas, ligadas a uma empresa e a um ODS. O índice de
  uma empresa em um ODS (`company_ods_scores`) é explicado pelas evidências que o compõem
  ([RF12]).
- **Empresa sem perfil.** O lado da empresa é opcional nas evidências e nos índices: um CNPJ
  pode ter evidência e índice antes de ter perfil cadastral.
- **Movimentação.** Cada empresa com perfil tem no máximo uma movimentação, que registra a
  última mudança em um ou mais ODS ([RF33]).
- **Entidades isoladas.** `honeypot_hits` (registra só o IP), `company_removals` (guarda só o
  CNPJ retirado, cujo perfil já foi apagado) e `evidence_collection_clocks` (chave composta
  por fonte e CNPJ em texto) não se relacionam por identificador com outras coleções.

### 8.6.2 Modelo Físico

Decisões de modelagem que complementam a arquitetura (`14-Projeto-e-Arquitetura.md`):

- **Índices por ODS em coleção própria.** `company_ods_scores` guarda um documento por empresa
  e ODS, com a lista de contribuições embutida e campos desnormalizados de localização e
  CNAE. Assim, filtro e ordenação pelo índice de um ODS selecionado ([RF13], [RF14]) são
  atendidos por um único índice composto, sem varrer arrays embutidos em `company_profile`.
- **Última movimentação em coleção própria.** `company_movements` guarda um documento por
  empresa, ordenado por um único índice (`moved_at`, `cnpj`). A lista da tela principal ([RF34])
  custa o tamanho da página, e não o da base, e a coleção cresce com o número de empresas, e não
  com o tempo, porque não há histórico ([IND03]).
- **Fontes externas como entidade.** `data_sources` guarda prioridade na cadeia de fallback,
  rate limit, janela de cache e timeout de cada fonte, permitindo reordenar ou desabilitar uma
  fonte sem novo deploy.
- **Chaves de cifragem fora do banco.** O banco guarda apenas a versão da chave AES usada em
  cada documento (`encryption_key_version`), viabilizando rotação gradual.
- **Segredos apenas como hash.** Tokens de uso único, identificadores de sessão e chaves de API
  são persistidos somente como hash SHA-256.
- **Exclusão de conta sem soft delete.** `users` não tem `deleted_at`: a exclusão (UC05) remove
  o documento e seus dependentes, em conformidade com o direito de eliminação da LGPD.
- **Upsert idempotente de evidências.** `evidence_normalized.evidence_key` é uma chave
  determinística por registro de fonte e empresa (`<fonte>:<cnpj>:<referência>`; e
  `<fonte>:<cnpj>#NOT_FOUND` ou `#UNKNOWN` para o resultado da consulta), permitindo reprocessar
  um dump sem duplicar evidências e sem que a mesma referência em duas empresas se sobrescreva.

<p align="center"><b>Diagrama 42 - Modelo Físico de Dados</b></p>

<div align="center">

![Modelo de Dados do BIOS](assets/database/bios-database.svg)

</div>

## 8.7 Diagramas de Arquitetura (C4)

Os diagramas 43 e 44 representam a arquitetura do BIOS nos dois primeiros níveis do modelo C4.
O estilo arquitetural e a organização do código estão em `14-Projeto-e-Arquitetura.md`, seção 6,
com os diagramas 45 a 47 redesenhados para leitura (contexto, arquitetura e código), e a
justificativa das decisões arquiteturais segundo a ISO/IEC 25010:2023, na seção 7.

### 8.7.1 Nível 1 — Contexto

O diagrama 43 situa o BIOS entre seus usuários e os sistemas externos com os quais se integra:
o usuário consulta, filtra e exporta empresas via HTTPS; sistemas de terceiros e CRMs consomem a API
pública com chave de API; o BIOS consome BrasilAPI/OpenCNPJ/Minha Receita, IBGE, IBAMA (lote diário),
CGU (CEIS/CNEP), GHG Protocol (best-effort) e ViaCEP, e envia e-mails por servidor SMTP.

<p align="center"><b>Diagrama 43 - C4 Nível 1: Contexto</b></p>

<div align="center">

![Diagrama de Contexto C4 do BIOS](assets/diagrams/images/bios-context.svg)

</div>

### 8.7.2 Nível 2 — Contêineres

O diagrama 44 detalha os contêineres do BIOS:

| Contêiner | Tecnologia | Responsabilidade |
| --- | --- | --- |
| Front-end BIOS | Angular | SPA de consulta, filtros, panorama, gráficos, explicação do índice, exportação e painel de conta. |
| Versão de apresentação | Angular + Vercel | Mesmo front-end, com a API simulada no navegador e base estática, sem servidor. Entrada direta em `/demonstracao`. |
| `bios-core-api` | NestJS/TypeScript | Orquestração, API pública, contas e chaves de API, busca e filtros, explicabilidade e exportação XLSX. Hospeda também os módulos de ingestão e os consumidores de fila descritos abaixo. |
| Ingestão cadastral (módulos do core) | NestJS/TypeScript + BullMQ | Adapter `ReceitaDataSource` com cadeia de fallback BrasilAPI → OpenCNPJ → Minha Receita; CNAE via IBGE. Consumidor da fila `company-profile`. |
| Ingestão ambiental (módulos do core) | NestJS/TypeScript + BullMQ | Adapters `IbamaDataSource` e `CguDataSource`; normaliza evidências e calcula índice e confiança por ODS. |
| Inventário GHG (módulo do core) | NestJS/TypeScript | Adapter `GhgDataSource` isolado; consulta best-effort, não bloqueante, com timeout. |
| Cache e Filas | Redis | Cache de consultas por janela de validade; filas e jobs agendados do BullMQ. |
| Banco de Dados | MongoDB (Prisma v6) | Coleções de evidências, perfis, ODS, contas e chaves de API (hash). |

Os módulos de ingestão rodam no processo do `bios-core-api`, como consumidores de fila. Quem
publica o job e quem o atende conversam exclusivamente via filas BullMQ sobre o Redis, sem
chamada direta entre si; por isso um consumidor pode ser movido para um processo próprio sem
alterar o contrato do job (ver `14-Projeto-e-Arquitetura.md`, seção 2).

<p align="center"><b>Diagrama 44 - C4 Nível 2: Contêineres</b></p>

<div align="center">

![Diagrama de Contêineres C4 do BIOS](assets/diagrams/images/bios-architecture.svg)

</div>

> O diagrama separa a ingestão cadastral, a ambiental e o GHG como blocos distintos por assunto.
> Na implementação, esses blocos são módulos e consumidores de fila do próprio `bios-core-api`,
> como descrito na tabela acima.
