# LH Pet – Sistema de Controle Interno (ASP.NET Core MVC)

Primeira etapa do sistema da clínica veterinária **LH Pet**: uma aplicação web em .NET com arquitetura **MVC**, que cria os models **Cliente** e **Fornecedor**, popula objetos no controller e exibe duas listas (clientes e fornecedores) em uma página Bootstrap.

> **Escopo desta etapa:** os dados ficam em memória, escritos diretamente no código. Não há banco de dados. A persistência será adicionada em uma etapa futura, quando a base da empresa for migrada para o sistema.

---

## 1. Arquitetura MVC

| Camada | Responsabilidade | Neste projeto |
|---|---|---|
| **Model** | Define os dados (tipos, atributos, comportamentos) e o acesso a eles | `Cliente.cs`, `Fornecedor.cs` |
| **View** | Interface apresentada ao usuário | `Views/Home/Index.cshtml` |
| **Controller** | Lógica do sistema; recebe a requisição, prepara os dados e escolhe a view | `HomeController.cs` |

Fluxo desta aplicação: o navegador acessa a página inicial → o `HomeController` (action `Index`) cria os objetos, monta as listas e as envia pelo `ViewBag` → a view percorre as listas com `@foreach` e desenha as tabelas.

## 2. Pré-requisitos

- [.NET SDK 6.0](https://dotnet.microsoft.com/download) ou superior
- Visual Studio Code (recomendado) com a extensão C#
- Um navegador de internet

Confira a versão instalada no terminal (cmd ou PowerShell):

```
dotnet --version
```

A atividade foi escrita para a versão **6.0**. Em versões mais novas o código funciona, mas o template gerado pode ter pequenas diferenças (por exemplo, o número da porta).

## 3. Arquivos deste pacote

```
LHPet_arquivos/
├── Models/
│   ├── Cliente.cs          → model Cliente
│   └── Fornecedor.cs       → model Fornecedor
├── Controllers/
│   └── HomeController.cs   → cria objetos, monta listas e envia para a view
└── Views/
    └── Home/
        └── Index.cshtml    → template Bootstrap com as tabelas preenchidas
```

## 4. Como montar e executar

**1. Crie o projeto base** (em uma pasta de sua escolha):

```
dotnet new mvc -o LHPet
cd LHPet
```

**2. Copie os arquivos deste pacote** para as pastas de mesmo nome dentro de `LHPet`:

| Arquivo | Destino |
|---|---|
| `Models/Cliente.cs` | `LHPet/Models/` (arquivo novo) |
| `Models/Fornecedor.cs` | `LHPet/Models/` (arquivo novo) |
| `Controllers/HomeController.cs` | `LHPet/Controllers/` (**substitui** o existente) |
| `Views/Home/Index.cshtml` | `LHPet/Views/Home/` (**substitui** o existente) |

Se o sistema perguntar, confirme a substituição.

**3. (Opcional) Abra no VS Code** para conferir o código:

```
code .
```

**4. Execute a aplicação:**

```
dotnet run
```

**5. Acesse o endereço** exibido no terminal, na linha `Now listening on:` (por exemplo, `https://localhost:7072` ou `http://localhost:5103`). A porta varia de máquina para máquina.

**6. Para encerrar,** volte ao terminal e pressione `Ctrl + C`.

## 5. Resultado esperado

A página inicial mostra o título **"Sistema de Controle Interno - LH Pet"** e duas tabelas:

- **Lista de clientes:** Id, Nome, CPF, E-mail e Paciente (pet), com 5 registros.
- **Lista de fornecedores:** Id, Nome, CNPJ e E-mail, com 5 registros.

## 6. Como o código funciona

**Models** – cada classe declara as propriedades (`get; set;`) e um construtor que exige todos os valores na criação da instância:

```csharp
Cliente cliente1 = new Cliente(01, "Arthur A. Ferreira", "857.032.950-41",
                               "arthur.antunes@sp.senai.br", "Madruga");
```

**Controller** – na action `Index`, os objetos são adicionados a `List<Cliente>` e `List<Fornecedor>` e enviados à view:

```csharp
ViewBag.listaClientes = listaClientes;
ViewBag.listaFornecedores = listaFornecedores;
return View();
```

**View** – cada lista é percorrida e uma linha de tabela é gerada por item:

```cshtml
@foreach (var item in @ViewBag.listaClientes)
{
    <tr>
        <th scope="row">@item.Id</th>
        <td>@item.Nome</td>
        ...
    </tr>
}
```

## 7. Problemas comuns

| Sintoma | O que fazer |
|---|---|
| `dotnet` não é reconhecido como comando | Instale o .NET SDK e reabra o terminal. |
| Aviso de certificado HTTPS no navegador | Rode `dotnet dev-certs https --trust` ou acesse o endereço `http://` exibido no terminal. |
| Erro de porta em uso | Encerre a execução anterior com `Ctrl + C` ou feche o terminal antigo. |
| A página mostra o texto "Welcome" padrão | O `Index.cshtml` não foi substituído; copie-o novamente para `Views/Home/`. |
| Erro `ErrorViewModel` não encontrado | O arquivo `Models/ErrorViewModel.cs` faz parte do template; não o apague. |
| Alterações não aparecem | Pare a aplicação (`Ctrl + C`) e execute `dotnet run` de novo. |

## 8. Próximos passos

- Adaptar o sistema para **persistência em banco de dados** (por exemplo, com Entity Framework Core).
- Substituir os dados fixos do controller por dados vindos do banco.
- Criar novos models, controllers e views conforme a clínica migrar sua base para o sistema.
