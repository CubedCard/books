# Chapter 4 — Integrating Bounded Contexts

## Key Ideas
- **Bounded contexts do collaborate** — Contexts are separated to give their models clear boundaries, but they still need to communicate and exchange data.
- **Ubiquitous language crosses context boundaries** — Bounded contexts may translate concepts as needed so each context can keep a model that fits its own meaning and responsibilities.
- **Partnership requires close coordination** — Two bounded contexts can evolve and integrate in an ad hoc manner when their teams work together and coordinate changes.
- **Shared kernel reuses an intentional overlap** — Two or more contexts share a limited part of a model or implementation that is important to each of them, making that shared piece a coordination point.
- **Conformist favors the upstream model** — The consumer conforms to the supplier's model instead of adding a translation layer, accepting external complexity to reduce integration work.
- **Anti-corruption layer protects the consumer** — The consumer translates incoming data or concepts into the model it needs, leaving its own domain language and design protected from the supplier's model.
- **Open-host service exposes a stable public interface** — The provider offers a published integration interface, such as versioned APIs, so consumers can migrate independently and adapt to breaking changes at their own pace.
- **Published language defines a shared contract** — An explicit, documented exchange format gives contexts a common language for integration and is especially useful as part of an open-host service.
- **Separate ways may be cheaper** — If integration cost exceeds the benefit, especially for a generic subdomain or a non-core capability, duplicated implementation can be the more economical choice.
- **Context maps visualize relationships** — A context map describes the bounded contexts in a system and how they integrate, making collaboration patterns and dependencies easier to understand.
- **Create a context map for the current project** — Mapping the existing bounded contexts and their integration choices would clarify where translation, coupling, and independent evolution occur.

## Core Message
> Bounded contexts integrate through deliberate collaboration patterns, and the best pattern is the one that balances model independence, coordination cost, and the value of integration.
