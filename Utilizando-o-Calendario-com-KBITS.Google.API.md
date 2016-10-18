## Como utilizar o Google Calendar com  KBITS.Google.API

A [Documentação do Google](https://developers.google.com/admin-sdk/groups-settings/quickstart/dotnet) explica 3 passos para utilizar a Api Calendar.

Com a utilização da API, é necessário apenas realizar o primeiro passo.

Em Seguida ,após referenciar a DLL,Implementar a funcionalidade desejada.

### Autenticação

Para utilizar qualquer evento é necessário uma autenticação do Usuario.

```cs
Autenticacao autenticacao = new Autenticacao();
autenticacao.ArquivoJson = "client_secret.json";
autenticacao.NomeAplicacao = "KBIT Exemplo";
autenticacao.Permissao = Permissao.Total;
autenticacao.Produto = Produto.Agenda;
```

### Inserindo Evento

```cs
GoogleAgenda googleAgenda = new GoogleAgenda(autenticacao);
Calendario calendario = new Calendario();
calendario.Id = "primary";

Evento evento = new Evento();
evento.Titulo = "EXEMPLO DE EVENTO";
evento.Descricao = "EXEMPLO UTILIZANDO A KBITS.GOOGLE.API";
evento.DataInicial = DateTime.Now;
evento.DataFinal = DateTime.Now;

googleAgenda.InserirEvento(evento, calendario);
```

### Listar Calendarios

```cs
GoogleAgenda googleAgenda = new GoogleAgenda(autenticacao);

List<Calendario> calendarios = googleAgenda.ListarCalendarios();

StringBuilder sb = new StringBuilder();
sb.AppendLine("CALENDARIOS: ");
sb.AppendLine("");

foreach (Calendario calendario in calendarios)
{
  if (!string.IsNullOrEmpty(calendario.Descricao))
        sb.AppendLine("Descrição: " + calendario.Descricao);
}

MessageBox.Show(sb.ToString(), "Calendarios", MessageBoxButtons.OK
, MessageBoxIcon.Information);
```

### Listar Eventos

```cs
GoogleAgenda googleAgenda = new GoogleAgenda(autenticacao);

Calendario calendario = new Calendario();
calendario.Id = "primary";
List<Evento> eventos = googleAgenda.ListarEventos(calendario);

StringBuilder sb = new StringBuilder();
sb.AppendLine("EVENTOS: ");
sb.AppendLine("");

foreach (Evento evento in eventos)
{
    sb.AppendLine( "TITULO: " + evento.Titulo);
}

MessageBox.Show(sb.ToString(), "Eventos", MessageBoxButtons.OK
, MessageBoxIcon.Information);
```