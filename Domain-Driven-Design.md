## Knowledge Crunching

* Accountants crunch numbers, modelers crunch knowledge
* Models are simplifications and abstractions, and necessarily leave things out that aren't core
* Models should create shared language between technical and non-technical people
* It's not just finding nouns- important business rules also need to be encoded in the model
* Modeling is ongoing work. As you learn more, your model will add, remove, and change.

## Ubiquitous Language

Use the same language for requirements, design, and implementation. If a non-technical expert can't understand your model, it's not a very good model. The model isn't the diagram, the diagram is a representation of part of the model.

Every translation between domain and technical experts dulls communication.

It's not just nouns, but also the nature of the interactions that need to be modeled.

Using the language of the model constantly in all communication will push the weaknesses of the model to the front. Any time a domain expert thinks the language of the model is awkward or people are using the language awkwardly or inconsistently, it's a sign that the model needs tweaking. Changes to the language everyone speaks should be reflected as changes to the domain model.

Use spoken language a way to rephrase the domain langauge many different ways. Aim for conciseness. People are naturally more playful with spoken language. Try to describe different scenarios out loud using the domain language.

The more people who use the language of the model, the more weaknesses will be discovered with it.

Technical experts and domain experts will always have some language of their own, but there shouldn't be alternate vocabularies for the same things.

Diagrams are meant to facilitate discussion. They shouldn't be considered comprehensive or authoritative, and they should have as little detail as possible.

If you use written documents, they shouldn't be redundant with code. They should illustrate simple versions of high-level ideas, or explain difficult domain concepts visually. They should "work for a living", meaning that no one should update a diagram just to update it; it should be updated as it's used.

## Binding Model and Implementation

Models need to be expressed in code to be useful. If the modelers and the coders are different people, these are bound to get out of sync.

Modeling pretty much needs to be done in an OO language because the language needs to directly support modeling. Objects can't just be fancy data structures, they need to capture behavior too.

Separate "analysis" models include extra detail that distracts, and inevitably misses important abstractions. Furthermore, domains are at least partially understood through the process of working with them.

It's difficult to make a model reflect both the domain and the software design, but it's worth the effort because it makes the model relevant.

## Isolating the Domain

Take out both UI and infrastructure considerations from domain models.
