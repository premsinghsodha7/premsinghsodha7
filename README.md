# Hi, I'm Prem Singh 👋

**Lead Mobile Engineer · Applied AI & LLM Engineer · Android · iOS · Flutter · Kotlin Multiplatform**

Based in Dubai, UAE · Building Mobile and cross-platform apps at **Synechron**

<img src="https://raw.githubusercontent.com/premsinghsodha7/premsinghsodha7/main/assets/mobile-ai-profile.svg" alt="Prem Singh: Lead Mobile Engineer and Applied AI/LLM Engineer, working across Android, iOS, Flutter, Kotlin Multiplatform, RAG and LLM tooling" width="100%" />

## Selected projects

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/premsinghsodha7/AIEngineeringLab"><img src="https://raw.githubusercontent.com/premsinghsodha7/premsinghsodha7/main/assets/ai-project-card.svg" alt="AIEngineeringLab: local LLM, cited RAG retrieval, Qwen via Ollama, evaluation, privacy, and synthetic data" width="100%" /></a>
      <p><a href="https://github.com/premsinghsodha7/AIEngineeringLab"><strong>AIEngineeringLab</strong></a><br/>Local LLM · RAG · Evaluation</p>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/premsinghsodha7/FintechFlow"><img src="https://raw.githubusercontent.com/premsinghsodha7/FintechFlow/main/screenshots/app-preview.jpg" alt="FintechFlow Android banking demo preview" width="100%" /></a>
      <p><a href="https://github.com/premsinghsodha7/FintechFlow"><strong>FintechFlow</strong></a><br/>Android · Compose · Fintech</p>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/premsinghsodha7/FintechFlowKMP"><img src="https://raw.githubusercontent.com/premsinghsodha7/FintechFlowKMP/main/screenshots/app-preview.png" alt="FintechFlow KMP app preview" width="100%" /></a>
      <p><a href="https://github.com/premsinghsodha7/FintechFlowKMP"><strong>FintechFlow KMP</strong></a><br/>Android · iOS · Compose Multiplatform</p>
    </td>
  </tr>
</table>

[Explore the AI and LLM projects](https://github.com/premsinghsodha7/AIEngineeringLab) · [Browse all repositories](https://github.com/premsinghsodha7?tab=repositories)

### Mobile & multiplatform

[![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/) [![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/) [![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose) [![Kotlin Multiplatform](https://img.shields.io/badge/Kotlin%20Multiplatform-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/multiplatform/) [![iOS](https://img.shields.io/badge/iOS-111111?style=for-the-badge&logo=apple&logoColor=white)](https://developer.apple.com/ios/) [![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)

### Applied AI, LLM & developer tools

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/) [![Ollama](https://img.shields.io/badge/Ollama-181818?style=for-the-badge&logo=ollama&logoColor=white)](https://ollama.com/) [![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/) ![LLM applications](https://img.shields.io/badge/LLM%20Applications-6B5CE7?style=for-the-badge) ![RAG](https://img.shields.io/badge/RAG-11A5A5?style=for-the-badge) ![Evaluation & privacy](https://img.shields.io/badge/Evaluation%20%26%20Privacy-344563?style=for-the-badge)

[Social profile](https://premsinghsodha7.github.io/) · [Android & Kotlin portfolio](https://premsinghsodha7.github.io/portfolio.html)

[LinkedIn](https://www.linkedin.com/in/premsinghsodha7/) · [Medium](https://premsinghsodha7.medium.com/) · [DEV](https://dev.to/prem_singh_1997) · [Hashnode](https://hashnode.com/@prem1997)

I lead mobile product engineering across Android, iOS, Flutter, and Kotlin Multiplatform. I also build applied AI and LLM projects, with a focus on practical model integration, retrieval, evaluation, and responsible product boundaries.

My work combines clear architecture, reusable UI, testable application rules, and documented delivery. Finance projects use fictional data and are clearly scoped as portfolio demonstrations.

## Applied AI & LLM engineering

Project work explores local LLM integration, retrieval-augmented generation, prompt evaluation, model readiness, privacy-aware workflows, and supervised agent design.

### [AgentPilot](https://github.com/premsinghsodha7/AgentPilot)

An experimental supervised browser agent that uses a local vision model to propose actions, requests human approval at each step, and records a metadata-only audit trail. It is an early prototype; model-driven browser execution has not yet been verified.


### [AIEngineeringLab](https://github.com/premsinghsodha7/AIEngineeringLab)

A public collection of local-first LLM tools for prompt evaluation, RAG retrieval metrics, model endpoint readiness, and prompt privacy, plus LedgerCopilot: a synthetic fintech support agent integrating Qwen through Ollama with cited policy retrieval, read-only tools, bounded execution, and evaluation scenarios.

**Stack:** Python · Ollama · Qwen3.5 · BM25 retrieval · LLM evaluation · privacy-aware agent design

## Mobile engineering focus

- **Application architecture:** explicit boundaries between domain rules, data implementations, ViewModels, and Compose UI.
- **Reusable components:** shared presentation APIs packaged separately from their consuming application.
- **State management:** reactive data flows and read-only state exposed to the UI.
- **Data handling:** local persistence where required, with clear limits for in-memory demonstrations.
- **Delivery discipline:** documented setup, focused unit tests, and automated build workflows.
- **Multiplatform development:** shared Compose UI and app behavior with platform-specific entry points.

## Featured projects

### [FintechFlow](https://github.com/premsinghsodha7/FintechFlow)

**Android architecture and finance interactions**

A fictional banking application demonstrating an account dashboard, transaction filters, validated transfers, spending insights, and card controls.

**Engineering highlights**

- Separates domain models and the repository contract from the in-memory data implementation and Compose screens.
- Uses a ViewModel to expose read-only dashboard state backed by StateFlow.
- Parses transfer input into integer minor currency units using decimal arithmetic.
- Validates missing recipients, invalid amounts, and insufficient funds before updating demo account state.
- Includes repository tests covering successful transfers and rejected operations.
- Configures GitHub Actions to run unit tests and assemble the debug APK.

**Stack:** Kotlin · Jetpack Compose · Material 3 · ViewModel · StateFlow · JUnit

**Scope:** Local, fictional data held in memory. No backend, authentication, bank connection, or payment processing.

[Architecture and setup](https://github.com/premsinghsodha7/FintechFlow#readme) · [App preview](https://raw.githubusercontent.com/premsinghsodha7/FintechFlow/main/screenshots/app-preview.jpg)

### [ComposeKit](https://github.com/premsinghsodha7/ComposeKit)

**Reusable finance UI and library boundaries**

A Jetpack Compose component library with a separate runnable demo application. The project demonstrates how finance presentation components can be packaged for integration into another Android app.

**Engineering highlights**

- Separates the reusable `composekit` library from the consuming `demo` module.
- Provides balance cards, amount fields, transaction rows, account rows, budget summaries, and payment card previews.
- Includes transfer status and fee breakdown components.
- Supports enabled and loading action states, amount validation feedback, and selectable theme palettes.
- Keeps payment execution and financial data storage outside the presentation library.
- Includes amount-input policy tests.
- Configures GitHub Actions to run unit tests and assemble the demo APK.

**Stack:** Kotlin · Jetpack Compose · Material 3 · Android Library · Gradle · JUnit

**Scope:** A portfolio UI library with fictional sample values. Components do not process payments or connect to a backend.

[Component catalog and integration](https://github.com/premsinghsodha7/ComposeKit#readme) · [App preview](https://raw.githubusercontent.com/premsinghsodha7/ComposeKit/main/screenshots/app-preview.jpg)

### [PantryPal](https://github.com/premsinghsodha7/PantryPal)

**Local persistence and reactive Android state**

An offline pantry companion with expiry tracking, item search, category filters, shopping lists, and meal planning.

**Engineering highlights**

- Persists pantry entries through Room entities and a DAO.
- Observes database changes through Flow and exposes entries as ViewModel StateFlow.
- Uses coroutines for database writes.
- Separates expiry summaries and display rules into domain functions.
- Includes unit tests for expiry windows and date labels.
- Configures GitHub Actions to run unit tests and assemble the debug APK.

**Stack:** Kotlin · Jetpack Compose · Room · Coroutines · Flow · StateFlow · ViewModel

**Scope:** Pantry entries are stored locally on the device, without an account or cloud service.

[Implementation and setup](https://github.com/premsinghsodha7/PantryPal#readme) · [App preview](https://raw.githubusercontent.com/premsinghsodha7/PantryPal/main/screenshots/app-preview.jpg)

## Kotlin Multiplatform projects

### [FintechFlow KMP](https://github.com/premsinghsodha7/FintechFlowKMP)

**Shared finance UI and platform integration**

A Compose Multiplatform finance dashboard with sample account activity, demo transfers, card controls, and light and dark themes.

- Places shared Compose UI and application behavior in `commonMain`.
- Includes Android and desktop entry points.
- Provides an iOS Compose controller and device/simulator framework targets.
- Configures GitHub Actions to assemble Android and compile the desktop UI.

**Stack:** Kotlin Multiplatform · Compose Multiplatform · Material 3 · Gradle

**Scope:** Fictional data held in memory. Building and launching an iOS application requires Xcode.

[Project details](https://github.com/premsinghsodha7/FintechFlowKMP#readme) · [Android preview](https://raw.githubusercontent.com/premsinghsodha7/FintechFlowKMP/main/screenshots/app-preview.png)

### [HabitGarden KMP](https://github.com/premsinghsodha7/HabitGardenKMP)

**Shared habit interactions and Compose UI**

A multiplatform habit companion with daily check-ins, weekly progress, streak insights, and selectable Meadow, Sky, and Dusk themes.

- Shares Compose UI and habit behavior in `commonMain`.
- Includes Android and desktop entry points and an iOS Compose controller.
- Keeps the demonstration self-contained with session-based, in-memory state.

**Stack:** Kotlin Multiplatform · Compose Multiplatform · Gradle

**Scope:** Habit progress lasts for the current app session. Building and launching an iOS application requires Xcode.

[Project details](https://github.com/premsinghsodha7/HabitGardenKMP#readme) · [Android preview](https://raw.githubusercontent.com/premsinghsodha7/HabitGardenKMP/main/screenshots/app-preview.png)

### [Roamly KMP](https://github.com/premsinghsodha7/RoamlyKMP)

**A calmer way to plan a trip**

A Kotlin Multiplatform travel planner with a shared Compose interface for trip highlights, a five-day itinerary, budget tracking, and packing.

- Uses shared Compose UI across Android, the iOS framework, and desktop.
- Includes three visual themes, selectable itinerary days, a sample expense action, and a tappable packing checklist.
- Provides an Android launcher mark and a vector interface preview in the README.
- GitHub Actions successfully assembles Android, compiles desktop, and links the iOS simulator framework.

**Stack:** Kotlin Multiplatform · Compose Multiplatform · Material 3 · GitHub Actions

**Scope:** Fictional Lisbon itinerary and sample prices. No travel service, map, account, or payment integration.

[Project details](https://github.com/premsinghsodha7/RoamlyKMP#readme) · [Interface preview](https://raw.githubusercontent.com/premsinghsodha7/RoamlyKMP/main/docs/ui-preview.svg)

### [A11y Lens KMP](https://github.com/premsinghsodha7/A11yLensKMP)

**A shared accessibility review workbench**

A Kotlin Multiplatform Compose demo for exploring text scaling, contrast, touch target sizes, and team review checks.

- Includes an interactive sample screen, live contrast ratio calculations, target-size checks, and a tappable review guide.
- Shares the screen across Android, iOS framework, and desktop targets.
- Uses a branded Android launcher icon and a vector interface preview.
- GitHub Actions builds Android, compiles desktop, and links the iOS simulator framework.

**Stack:** Kotlin Multiplatform · Compose Multiplatform · Material 3 · GitHub Actions

**Scope:** A design and learning aid. It does not scan other apps or certify WCAG conformance.

[Project details](https://github.com/premsinghsodha7/A11yLensKMP#readme) · [Interface preview](https://raw.githubusercontent.com/premsinghsodha7/A11yLensKMP/main/docs/ui-preview.svg)


### [Receipt Lens KMP](https://github.com/premsinghsodha7/ReceiptLensKMP)

**Android OCR with a shared receipt-review core**

A Kotlin Multiplatform sample that uses Google ML Kit Text Recognition on Android and shares plain OCR data plus cautious receipt-field suggestions through `commonMain`.

- Keeps image and ML Kit APIs on Android; presents editable candidates beside the original image.
- Retains multiple review drafts and saves fields only after explicit confirmation.
- Uses a bundled Latin-script recognizer, a built-in sample receipt, and a session-only shelf.
- GitHub Actions successfully assembles Android and links the iOS simulator core framework.

**Stack:** Kotlin · Kotlin Multiplatform · Jetpack Compose · Google ML Kit Text Recognition v2

**Scope:** The iOS OCR adapter and UI are not implemented. Receipt suggestions are not verified financial data, and session data is not persisted.

[Project details](https://github.com/premsinghsodha7/ReceiptLensKMP#readme) · [Interface preview](https://raw.githubusercontent.com/premsinghsodha7/ReceiptLensKMP/main/docs/ui-preview.svg)

## More Android work

### [HabitGarden](https://github.com/premsinghsodha7/HabitGarden)

**On-device storage and testable habit rules**

A native Android habit tracker with daily check-ins, consecutive-day streaks, weekly insights, and selectable themes.

- Stores habit data in private app preferences across app restarts.
- Separates local storage from habit and progress rules.
- Includes unit tests for consecutive streak behavior and progress calculations.
- Configures GitHub Actions to run unit tests and assemble the debug APK.

**Stack:** Kotlin · Jetpack Compose · ViewModel · Local Preferences · JUnit

[Project details](https://github.com/premsinghsodha7/HabitGarden#readme) · [App preview](https://raw.githubusercontent.com/premsinghsodha7/HabitGarden/main/screenshots/app-preview.jpg)

## Technical toolkit

| Area | Technologies and practices |
| --- | --- |
| Core language | Kotlin |
| Android UI | Jetpack Compose, Material 3 |
| Application structure | Repository contracts, ViewModels, separated domain rules |
| Asynchronous work and state | Coroutines, Flow, StateFlow |
| Local storage | Room, app preferences |
| Multiplatform | Kotlin Multiplatform, Compose Multiplatform |
| Testing | JUnit, domain-rule tests, repository behavior tests |
| Build and workflow | Gradle, Git, GitHub Actions, Android Studio |

## Explore and connect

The repositories include implementation details, setup instructions, screenshots, and documented limitations. Finance projects use fictional data and demonstrate UI and application behavior.

[Browse all repositories](https://github.com/premsinghsodha7?tab=repositories) · [Connect on LinkedIn](https://www.linkedin.com/in/premsinghsodha7/)

[Medium](https://premsinghsodha7.medium.com/) · [DEV](https://dev.to/prem_singh_1997) · [Hashnode](https://hashnode.com/@prem1997)
