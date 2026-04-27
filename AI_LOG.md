AI_LOG.md
Tools used
- ChatGPT — used for step-by-step guidance on architecture, debugging build issues, and implementing UI/features in Jetpack Compose
- Android Studio AI Assistant — used for quick fixes, import suggestions, and resolving compilation issues during development
Significant prompts
24/04/2026
1. Project setup with MVVM + Hilt
Prompt:
"Give me steps to create an Android app with MVVM and Hilt"
What AI produced:
- Project setup steps
- Gradle dependencies
- Suggested MVVM structure
What I kept / rejected and WHY:
- ✅ Kept MVVM structure (data, domain, ui, viewmodel)
- ✅ Followed Hilt setup
- ❌ Adjusted package name
- Reason: maintain consistency with app identity ("com.nithish.unrealizedpl")
2. Handling compileSdk dependency issue
Prompt:
"core-ktx requires compileSdk 35 but my project uses 34"
What AI produced:
- Suggested upgrading compileSdk
What I kept / rejected and WHY:
- ❌ Rejected upgrading compileSdk
- ✅ Downgraded dependency instead
- Reason: assignment constraint requires compileSdk = 34
3. Repository using local JSON
Prompt:
"How to read JSON from assets and convert it into Kotlin objects"
What AI produced:
- Repository implementation using Gson
- JSON parsing logic
What I kept / rejected and WHY:
- ✅ Used JSON as data source
- ❌ Did not integrate API (Retrofit)
- Reason: simpler, faster, and aligns with assignment scope
- 25/04/2026
4. Fixing pull-to-refresh not working
Prompt:
"Fix pull-to-refresh in Jetpack Compose"
What AI produced:
- Suggested using Box + LazyColumn + pullRefresh modifier
What I kept / rejected and WHY:
- ✅ Refactored layout using Box + LazyColumn
- ❌ Rejected earlier Column-based structure
- Reason: correct gesture handling requires proper layout hierarchy
5. Refresh works but data not changing
Prompt:
"Pull-to-refresh works but values are not updating"
What AI produced:
- Suggested modifying data dynamically
What I kept / rejected and WHY:
- ✅ Simulated price updates in ViewModel
- ❌ Did not connect to real API
- Reason: keeps app realistic while staying within assignment scope
6. Navigation to detail screen
Prompt:
"Add navigation between list and detail screen in Compose"
What AI produced:
- Navigation setup with route arguments
What I kept / rejected and WHY:
- ✅ Implemented navigation
- ❌ Avoided passing complex objects
- Reason: simple and reliable routing
7. Handling empty and error states
Prompt:
"Handle empty data and JSON parsing errors in UI"
What AI produced:
- Conditional UI rendering approach
What I kept / rejected and WHY:
- ✅ Added empty state ("No holdings found")
- ✅ Added error state ("Something went wrong")
- ❌ Avoided overcomplicated UI logic
- Reason: improves UX while keeping code maintainable
A bug your AI introduced
Issue:
Pull-to-refresh initially did not work due to incorrect layout structure.
How I caught it:
UI did not respond to pull gesture and no loading indicator appeared.
Fix:
Refactored layout using Box and LazyColumn and correctly applied pullRefresh modifier.
A design choice you made against AI suggestion
AI suggestion:
Use a real API (Retrofit) for fetching stock data.
My decision:
Used local JSON instead.
Why:
- Faster to implement
- No dependency on external services
- Matches assignment recommendation
- Keeps app stable and predictable
Time split
- Design & setup: 25%
- Core implementation: 35%
- Prompting AI: 15%
- Reviewing AI output: 15%
- Debugging & testing: 10%
