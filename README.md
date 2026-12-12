# ValidationSummary with Model under static SSR client validation

Repro for a dotnet/aspnetcore issue: the .NET 11 client-side validation engine for static SSR forms fills a `ValidationSummary` that has `Model` set with field errors, and clears server-rendered model-level messages.

The first commit is the unmodified `dotnet new blazor -int None -n Repro` output. The second commit adds `Repro/Components/Pages/Form.razor`, a nav link and this README.

## Run

```
cd Repro
dotnet run
```

Open http://localhost:5295/form. The page has one static SSR `EditForm` with a `[Required]` email, a `ValidationMessage` for it and `<ValidationSummary Model="Model" />`. A valid submit adds a model-level message on the server through a `ValidationMessageStore` with `new FieldIdentifier(Model, string.Empty)`.

## Steps

1. Leave the email empty and press Submit. No POST is sent. "Email is required." appears beside the field and again in the summary.
2. Enter any value and press Submit. The POST response contains `<li class="validation-message">Model-level message from the server.</li>`. The loaded page shows an empty, hidden summary.
3. Open http://localhost:5295/form?enhance=true and repeat step 2. The message renders, then disappears on the first keystroke in the field.

## Expected

With `Model` set, the summary shows only model-level messages, as it does on the server render and in interactive render modes, and a server-rendered model-level message stays until the next POST.
