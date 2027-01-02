# RestfulToolkit

[![VS Code Extension](https://img.shields.io/badge/VS%20Code-Extension-blue.svg)](https://code.visualstudio.com/)
[![Version](https://img.shields.io/badge/version-0.0.11-green.svg)](https://github.com/tedburner/RestfulToolkit)
[![Installs](https://img.shields.io/badge/installs-559-blue.svg)](https://marketplace.visualstudio.com/items?itemName=kiturone.restful-toolkit)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**English** | [中文](README_CN.md)

RestfulToolkit brings the REST endpoint workflow from IntelliJ IDEA to VS Code. It keeps an index of every REST endpoint declared in your Java/Kotlin Spring MVC, Spring Boot, and JAX-RS controllers, so you can search an endpoint and jump straight to its source, copy its parameters, or turn it into a ready-to-send URL or cURL command — without starting the application or leaving the editor.

Everything runs locally against your source files. No server, annotation processor, or build step is required.

## Features

| Capability | What it does |
|------------|--------------|
| Endpoint search | Find endpoints by URL path, controller class, method name, HTTP method, camelCase acronym, or several words at once. Search works even while the initial index is still building. |
| Source navigation | Jump from a search result directly to the annotation line that declares the endpoint. |
| Request parameters | Copy an endpoint's parameters as URL query params, a JSON body, form data, or an `x-www-form-urlencoded` body. |
| DTO field expansion | Expand `@RequestBody` / `@ModelAttribute` DTOs (including Java `record`s) up to three levels deep, skipping `static`, `transient`, and `@JsonIgnore` members. |
| Full URL | Build a complete URL with the correct base URL, context path, and query placeholders. |
| cURL command | Generate a `curl` command with method, headers, query params, and body — ready to import into Postman, Bruno, or Insomnia. |
| Base URL detection | Read the host and port from Spring configuration (`application.yml`, `application.properties`, profiles, and multi-module layouts) automatically. |
| JSON to DTO | Generate Java or Kotlin DTO classes from selected JSON or clipboard content. |
| Live updates | Saving a controller or DTO refreshes the affected endpoints automatically. |

## Supported Projects

### Frameworks

- Spring MVC / Spring Boot
- JAX-RS (`javax.ws.rs` or `jakarta.ws.rs`)

### File types

- Java (`*.java`)
- Kotlin (`*.kt`)

### Endpoint annotations

| Framework | Supported annotations |
|-----------|-----------------------|
| Spring | `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`, `@PatchMapping` |
| JAX-RS | `@Path`, `@GET`, `@POST`, `@PUT`, `@DELETE`, `@PATCH` |

Annotations that declare multiple paths, such as `@GetMapping({"/users", "/list"})`, are indexed as separate endpoints.

## Requirements

- VS Code 1.74 or newer
- A workspace containing Java or Kotlin source files

## Installation

Install from the Visual Studio Marketplace:

1. Open the Extensions view with `Ctrl+Shift+X`.
2. Search for **RestfulToolkit** published by **kiturone**, or use the direct link: <https://marketplace.visualstudio.com/items?itemName=kiturone.restful-toolkit>.
3. Click **Install**.

> Several similarly named REST extensions exist in the Marketplace. Make sure the publisher is `kiturone`.

From source:

```bash
git clone https://github.com/tedburner/RestfulToolkit.git
cd RestfulToolkit
npm install
npm run compile
```

Then press `F5` in VS Code to launch the Extension Development Host.

## Usage

### Search endpoints

Run the command from the Command Palette or with a shortcut:

- Command Palette: `RestfulToolkit: Search REST Endpoints`
- Windows/Linux: `Ctrl+Alt+N` or `Ctrl+\`
- macOS: `Cmd+Alt+N` or `Cmd+\`

Search understands:

- Path fragments: `users`
- HTTP methods: `post`
- Several words: `post create`
- camelCase acronyms: `dtc` matches `DataTransferController`

You can open search while the workspace is still being indexed: results already discovered are shown immediately and refresh automatically when indexing finishes. The number of results is controlled by `restfulToolkit.maxResults`.

### Copy endpoint parameters

In a Java or Kotlin editor, right-click a controller method (or place the cursor inside it) and choose `RestfulToolkit: Copy Endpoint Parameters`.

Supported parameter annotations:

| Framework | Annotations |
|-----------|-------------|
| Spring | `@RequestParam`, `@PathVariable`, `@RequestBody`, `@RequestPart`, `@ModelAttribute`, `@RequestHeader` |
| JAX-RS | `@PathParam`, `@QueryParam`, `@FormParam`, `@HeaderParam` |

Available formats:

- URL Params
- JSON Body
- Form Data
- x-www-form-urlencoded

`@RequestBody` and `@ModelAttribute` DTOs (including Java `record` components) are expanded into their fields when the DTO class can be resolved in the workspace, skipping `static`, `transient`, and `@JsonIgnore` members. Validation annotations (`@Valid`, `@NotBlank`, and similar), `@RequestParam(name = "...")`, arrays, varargs, and multi-argument generics are all handled. When `restfulToolkit.copyNameFormat` is not set, the naming style is inferred from the parameter names.

### Copy full URL

In a Java or Kotlin editor, right-click an endpoint method and choose `RestfulToolkit: Copy Full URL`.

If a Spring mapping declares several paths, the copy commands use the first path declared in the source; search still lists every declared path as its own endpoint.

Example output:

```text
http://localhost:8080/api/users/{id}?keyword=
```

Base URL resolution order:

1. `restfulToolkit.baseUrl` VS Code setting
2. `.restful-toolkit.json` in the resource's workspace folder
3. Spring configuration files such as `application.yml`, `application.properties`, `bootstrap.yml`, and profile-specific files (honoring `spring.profiles.active` and preferring the nearest module in multi-module projects)
4. Fallback `http://localhost:8080`

Detected values are kept in memory for the session and refreshed when a relevant Spring configuration file is created, edited, or deleted. In multi-root workspaces, the base URL and `maxResults` come from the folder of the file being acted on.

### Copy as cURL

In a Java or Kotlin editor, right-click an endpoint method and choose `RestfulToolkit: Copy as cURL`.

Example output:

```bash
curl -X POST 'http://localhost:8080/api/users' -H 'Content-Type: application/json' -d '{"name": "", "email": ""}'
```

The command includes the HTTP method, full URL, headers, and body where applicable. For Spring form requests, `@RequestParam` fields are placed in the form body by default, because the annotation alone does not distinguish form fields from URL query parameters.

### Generate DTO class from JSON

Right-click a folder in the Explorer and choose `RestfulToolkit: Generate DTO Class from JSON`.

The generator reads JSON from the current selection or the clipboard and supports:

- Java and Kotlin output
- Nested objects and arrays
- `@JsonProperty` to preserve original JSON keys
- Optional Lombok mode (`@Data`) for Java DTOs

### Refresh endpoints

Run `RestfulToolkit: Refresh Endpoints (Incremental/Full)` and pick a mode:

- **Incremental** — re-scans only files that changed since the last scan. This is the usual choice.
- **Full** — re-scans every matched file. Use it after changing `scanPaths`, or when results look incomplete.

### Create a project config file

Run `RestfulToolkit: Create Project Config File` to create `.restful-toolkit.json` in the workspace folder root. In a multi-root workspace, you choose which folder receives the file.

## Configuration

RestfulToolkit reads configuration from three levels, in priority order:

1. VS Code workspace settings
2. `.restful-toolkit.json` in the workspace folder root
3. Built-in defaults

| VS Code setting | Type | Default | Description |
|-----------------|------|---------|-------------|
| `restfulToolkit.scanPaths` | `array` | `["**/src/main/java/**/*.java", "**/src/main/kotlin/**/*.kt"]` | Glob patterns of files to scan. |
| `restfulToolkit.excludePaths` | `array` | `["**/src/test/**", "**/target/**", "**/build/**", "**/.gradle/**", "**/node_modules/**"]` | Glob patterns to skip. Patterns are matched relative to the containing workspace folder, so `module/build/**` also works. |
| `restfulToolkit.maxResults` | `number` | `100` | Maximum number of search results, clamped to 1–1000. |
| `restfulToolkit.copyNameFormat` | `string` | not set | Force the naming style used when copying parameters: `camelCase` or `snake_case`. When unset, the style is inferred from the parameter names. |
| `restfulToolkit.baseUrl` | `string` | `""` | Base URL for generated URLs and cURL commands. Leave empty to detect it from Spring configuration. |

`.restful-toolkit.json` accepts the same keys (without the `restfulToolkit.` prefix), including `baseUrl` and `copyNameFormat`:

```json
{
  "scanPaths": [
    "**/src/main/java/**/*.java",
    "**/src/main/kotlin/**/*.kt"
  ],
  "excludePaths": [
    "**/src/test/**",
    "**/target/**",
    "**/build/**"
  ],
  "maxResults": 100
}
```

Changes to `.restful-toolkit.json` reload settings and refresh endpoints automatically. In multi-root workspaces, each folder uses its own `.restful-toolkit.json`.

## Known Limitations

- Endpoints inherited from parent classes are not detected.
- Route placeholders such as `${api.path}` are not resolved.
- Routes registered through `@Configuration` classes are not detected.
- Kotlin string templates are only partially supported.
- Kotlin expression-body functions (`fun e() = service()`) are not detected.
- JAX-RS methods with nested generic return types such as `Map<String, List<String>>` are not detected; single-level generics are supported.
- Conditional annotations such as `@ConditionalOnProperty` are not evaluated.

Detection targets annotation-declared controller methods. Projects that register routes programmatically or through custom meta-annotations may see partial results.

## Troubleshooting

| Problem | What to try |
|---------|-------------|
| No endpoints found | Check `restfulToolkit.scanPaths` (or `scanPaths` in `.restful-toolkit.json`), then run a **Full** refresh. |
| Generated URL has the wrong host or port | Set `restfulToolkit.baseUrl`, or check `application.yml` / `application.properties`. |
| DTO fields are not expanded | Make sure the DTO class is in the workspace and imported by the controller file. |
| Search results look stale | Run a **Full** refresh. |
| Need diagnostics | Open the Output panel and select the **RestfulToolkit** channel. |

## Development

For the release process, see [docs/RELEASING.md](docs/RELEASING.md).

```bash
npm install
npm run compile
npm test
npm run build
```

Additional validation scripts:

```bash
npm run test:marketplace-stats
npm run test:curl-semantic
npm run test:dto-compile
node src/test/scripts/test-sample.js
node src/test/scripts/test-parameter-copy.js
node src/test/scripts/test-copy-url-curl.js
node src/test/scripts/test-all-files.js
node src/test/scripts/test-json-to-class.js
```

## Roadmap

- Micronaut and Quarkus support
- Spring Boot Actuator integration
- HTTP request execution inside VS Code
- Services tree view
- Inherited routes and `@Configuration`-class route registration
- Cross-session index persistence

## Feedback

Questions, bug reports, and feature requests are welcome in [GitHub Issues](https://github.com/tedburner/RestfulToolkit/issues).

## License

MIT. See [LICENSE](LICENSE).
