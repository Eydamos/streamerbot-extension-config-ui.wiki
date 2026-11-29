# Localization

Every text of a config can be given in several languages: the title of the config, titles and subtitles of pages and
groups, labels and help texts of fields, and labels of options.

## How it works

Every method that takes a text has a second overload with a language code in front.

```csharp
ConfigDefinition definition = ConfigBuilder
    .Create("anna", "greetings")
    .Title("Greetings")
    .Title("de", "Begrüßungen")
    .Text("greeting", f =>
        f.Label("Greeting")
            .Label("de", "Begrüßung")
            .Label("de-CH", "Grüessli")
            .Help("Said to every new viewer.")
            .Help("de", "Wird jedem neuen Zuschauer gesagt.")
            .Default("Hello")
    )
    .Build();
```

- The call without a language sets the **English** text. English is required for every text, it is the fallback.
- A language is a code such as `de` or `de-CH`. The spelling is normalized (`de-ch` and `de_CH` become `de-CH`). An
  invalid code is an error.
- A text must not be empty in any language.
- Giving the same language twice for the same text is an error.

## Options

The label of an option in a choice or multi choice is given with a lambda, with the same `Label` overloads:

```csharp
ConfigDefinition definition = ConfigBuilder
    .Create("anna", "modes")
    .Choice("mode", f =>
        f.Label("Mode")
            .Label("de", "Modus")
            .Option("fast", o => o.Label("Fast").Label("de", "Schnell"))
            .Option("slow", o => o.Label("Slow").Label("de", "Langsam"))
    )
    .Build();
```

The `value` of an option is not a text. It is stored as it is and is the same in all languages.
