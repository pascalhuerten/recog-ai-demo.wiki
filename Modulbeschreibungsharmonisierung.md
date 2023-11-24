Die Modulbeschreibungsharmonisierung ist eine zentrale Funktion dieser Anwendung. Sie ermöglicht die Vereinheitlichung und Anpassung von Modulbeschreibungen, um sie so leichter Module miteinander vergleichen zu können. Die App analysiert die hochgeladenen Modulbeschreibungen, übersetzt diese ins Deutsche und sorgt dafür, dass sie in einem vergleichbaren Format vorliegen. Dies hilft externe Module besser mit ihren internen Modulen zu vergleichen und zu bewerten. Dieser Prozess wird durch den Einsatz von generativen KI-Modellen unterstützt, die speziell entwickelte Anweisungen (Prompts) verwenden, um die Harmonisierung der Beschreibungen zu erleichtern, besonders dann, wenn die Modulbeschreibungen noch nicht in einem einheitlichen und Maschinen-lesbaren Format vorliegen.

Der Prozess der Modulbeschreibungsharmonisierung wird durch den folgenden Prompt im Code unterstützt, der an das generative KI-Modell gegeben wird:

```plaintext
Analysiere die gegebenen Modulbeschreibungen und fülle anschließend die Lücken in folgendem JSON sinvoll und in Deutscher Sprache aus. Der Workload sollte in Stunden pro Semester angegeben sein. Das Level bezieht sich auf das Bildungsniveau des Kurses und kann nur "Bachelor" oder "Master" enthalten. Wenn eine passende Information in der gegebenen Modulbeschreibung fehlt, soll das Attribut den Wert null bekommen. Achte darauf dass das Ergebnis valides JSON ist.

{
    "title": "",
    "credits": "",
    "workload": " Stunden",
    "learninggoals": [],
    "assessmenttype": "",
    "level": ""
}
```

Wichtig bei der Verwendung von diesem Prompt ist es, dass es klare Anweisungen für das Ausfüllen des JSON-Formats gibt. Präzise Anweisungen helfen, ungenaue oder irreführende Informationen zu vermeiden und ein valides JSON-Ergebnis zu erhalten, das die Grundlage für weitere Vergleiche und Bewertungen bildet.