# MauiAppFit

App pra registrar atividades físicas. Você cadastra exercícios com data, peso e observações, consulta a lista, busca, edita e exclui. Tudo salvo localmente no celular.

## Pra que serve

É um caderno de treinos digital. O usuário anota o que fez, quando fez, quanto pesava na época e qualquer observação relevante. Os dados ficam no SQLite do dispositivo — sem conta, sem nuvem, sem internet.

## Como funciona

### Telas e navegação

O app abre num **TabBar** com três abas:

| Aba | Tela | O que faz |
|-----|------|-----------|
| Nova Atividade | `CadastroAtividade` | Formulário pra criar ou editar |
| Minhas Atividades | `ListaAtividades` | Lista tudo que foi salvo |
| Sobre | `Sobre` | Tela estática de boas-vindas |

A `MainPage` do template MAUI ainda existe no projeto, mas não aparece nas abas — é resquício do scaffold inicial.

### Cadastro de atividade

Campos do formulário:

- **Id** — somente leitura, gerado automaticamente
- **Descrição** — nome da atividade (ex: "Corrida no parque")
- **Data** — `DatePicker`
- **Peso** — peso corporal no dia
- **Observações** — texto livre

A toolbar tem dois botões:
- **Nova** — limpa o formulário pra começar do zero
- **Salvar** — insert se não tem Id, update se já existe

Depois de salvar, mostra alerta de sucesso e volta pra lista.

### Lista de atividades

- `ListView` com Id, Descrição e Data
- **Buscar** — filtra por descrição (campo de busca + botão)
- **Atualizar** — pull-to-refresh e botão na toolbar
- **Detalhes** (swipe) — abre o cadastro em modo edição
- **Excluir** (swipe) — pede confirmação antes de apagar

A lista recarrega automaticamente quando a tela aparece (`OnAppearing`).

### Persistência

O banco SQLite fica em `Fit.db3` dentro da pasta de dados do app. Na primeira vez que alguém acessa `App.Database`, o helper cria a tabela `Atividade`.

Modelo de dados:

```
Atividade
├── Id (PK, auto-increment)
├── Descricao
├── Data
├── Peso
└── Observacoes
```

## Stack

- **.NET MAUI 10** com C# e XAML
- **Banco:** SQLite via `sqlite-net-pcl`
- **Arquitetura:** MVVM manual (`INotifyPropertyChanged` + `ICommand`)
- **Navegação:** Shell com TabBar e rotas nomeadas (`GoToAsync` com query params)

## Estrutura do projeto

```
MauiAppFit/
├── MauiAppFit.slnx
└── MauiAppFit/
    ├── Models/
    │   └── Atividade.cs
    ├── ViewModels/
    │   ├── CadastroAtividadeViewModel.cs
    │   └── ListaAtividadesViewModel.cs
    ├── Views/
    │   ├── CadastroAtividade.xaml(.cs)
    │   ├── ListaAtividades.xaml(.cs)
    │   └── Sobre.xaml(.cs)
    ├── Helpers/
    │   └── SQLiteDatabaseHelper.cs   # CRUD no banco
    ├── App.xaml(.cs)                  # Singleton App.Database
    ├── AppShell.xaml                  # TabBar com 3 abas
    └── MauiProgram.cs
```

Não tem pasta `Services/` — o acesso a dados fica no helper, chamado via `App.Database`.

### Fluxo de edição

```
ListaAtividades → swipe "Detalhes"
  → GoToAsync("//CadastroAtividade?parametro_id={id}")
  → ViewModel recebe via [QueryProperty]
  → Carrega atividade do banco e preenche o form
```

## Plataformas

| SO de build | O que compila |
|-------------|---------------|
| Linux | Android |
| macOS | Android, iOS, Mac Catalyst |
| Windows | Todas |

## Dependências

| Pacote | Uso |
|--------|-----|
| `Microsoft.Maui.Controls` | Framework MAUI |
| `Microsoft.Extensions.Logging.Debug` | Log em debug |
| `sqlite-net-pcl` 1.9.172 | ORM SQLite |

## Como rodar

```bash
cd MauiAppFit
dotnet restore
dotnet build MauiAppFit/MauiAppFit.csproj -f net10.0-android
dotnet build -t:Run -f net10.0-android MauiAppFit/MauiAppFit.csproj
```

Precisa do .NET 10 SDK com workload MAUI. Pra Android no Linux, emulador ou celular com depuração USB.

## Observações técnicas

- ViewModels são instanciados direto nas Views, sem injeção de dependência no `MauiProgram`
- O método `Search()` do helper interpola o texto direto na query SQL (cuidado com caracteres especiais)
- O `AppShell` referencia ícones (`exercicio.png`, `meus_exercicios.png`, `sobre.png`) que podem não estar na pasta `Resources/Images/`
- O retorno de `Update()` no helper tem tipo inconsistente (`Task<List<Atividade>>`)

## Ideias de evolução

Gráficos de evolução de peso, categorias de exercício, lembretes, exportação de dados, injeção de dependência, testes unitários nos ViewModels.
