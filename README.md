![A green-cloaked traveler and a floating wisp stand on a stone bridge between a programmer’s workshop and a glowing portal.](https://github.com/user-attachments/assets/4b4541b9-f75a-42d4-ae0a-6eb306ae7e4e)

# Musa · @ramusaaa

I write Go backends, run a Minecraft MMORPG called **Nevract**, and keep a couple of language models on my Mac. My favorite part of debugging is the moment a weird failure tells me something I didn’t know about my own code.

**Choose a path**　[⚒ Enter the workshop](#the-workshop) · [✦ Follow the wisp](#the-ai-lab) · [⬡ Step through the portal](#nevract)

## The workshop

**Routix** is the framework I’m building around Go’s `net/http`. It gives me handlers that return errors, middleware you can read in order, and typed contracts for the frontend. [Explore Routix](https://github.com/ramusaaa/routix)

<details>
<summary>Inspect the workbench · a save point in Go</summary>

```go
r := routix.New()
r.GET("/worlds/:name", func(c *routix.Context) error {
    return c.JSON(http.StatusOK, map[string]string{
        "world":      c.Param("name"),
        "checkpoint": "the stone bridge",
    })
})
```

Visit `/worlds/nevract` and the handler returns your world name and checkpoint.

</details>

## The AI lab

I run **Qwen3 4B and 8B locally with Ollama**. I’m sketching out a team of coding agents. The first handoff I want to try is a code review where one agent writes a patch and a second checks it against the failing Go test.

- **Coding with agents.** When I use Codex on Routix, it has to account for both the framework and the apps its CLI generates. A change can compile in the first and break the second. I wrote that distinction into the repo’s [agent guide](https://github.com/ramusaaa/routix/blob/main/AGENTS.md).
- **Extracting structured data.** GoScraper is where I’ve been exploring how to turn HTML into structured fields. Its extraction prototype has a model interface, a confidence threshold, and a fallback to CSS selectors. You can follow that decision in the [Go source](https://github.com/ramusaaa/goscraper/blob/main/pkg/ai/extractor.go).

## Nevract

On the other side of the portal is **Pillars**, the MMORPG world I’m building for Nevract. The network also has Skyblock and minigames. Paper and Velocity handle the server side, and players can join from Java or Bedrock. [Enter Nevract](https://nevract.com)

<details>
<summary>Talk to the world builder · what would you add next?</summary>

I’d like two players to ride the same mount through the Draconis ruins. One steers while the other gets to look around. That’s the kind of multiplayer moment I want to build a whole area around.

</details>

## Inventory

| Slot | Equipped |
| --- | --- |
| Backend | Go · Gin · Fiber · GORM · TypeScript · NestJS |
| Web | Vue 3 · Next.js · Nuxt · Tailwind CSS |
| Data | PostgreSQL · MySQL · Redis · RabbitMQ |
| AI | Ollama · Qwen3 · Codex · Python |
| Game servers | Java · Paper · Velocity |
| Infrastructure | Docker · Nginx · GitHub Actions · Cloudflare · Vercel |

<details>
<summary>Open the rest of the inventory</summary>

| Slot | Also in my toolkit |
| --- | --- |
| Languages & runtimes | C# · .NET · Rust · PHP · JavaScript · Node.js · Bun · Deno |
| Web & desktop | React · Express · Fastify · Laravel · Filament · Tauri · Vite |
| Storage & APIs | SQLite · MariaDB · SQL Server · MongoDB · Firebase · Prisma · GraphQL |
| Data science | NumPy · pandas · Matplotlib · TensorFlow · Keras |
| Delivery & tooling | AWS · Kubernetes · Jenkins · GitLab CI · Postman · Figma |

</details>

[Browse all repositories ↗](https://github.com/ramusaaa?tab=repositories) · [Read the Routix commit log ↗](https://github.com/ramusaaa/routix/commits/main/)
