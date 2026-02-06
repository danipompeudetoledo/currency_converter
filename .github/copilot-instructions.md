# AI Coding Agent Instructions - Currency Converter Project

## Project Overview
This is a JavaScript course project: a **Currency Converter** application. The goal is to build a functional converter that fetches real-time exchange rates and converts between multiple currencies.

## Architecture & Components

### Project Structure
```
src/
  ├── index.html          # Main entry point (form UI)
  ├── css/
  │   └── style.css       # Styling
  ├── js/
  │   ├── main.js         # App initialization & event listeners
  │   ├── converter.js    # Core conversion logic
  │   └── api.js          # Exchange rate API integration
```

### Key Components
- **UI Layer**: HTML form with currency dropdowns, amount input, convert button
- **Converter Logic**: Pure functions for currency calculations (`convertCurrency()`, `roundAmount()`)
- **API Integration**: Fetch exchange rates from free API (e.g., exchangerate-api.com, fixer.io)
- **State Management**: Simple object holding current rates and selected currencies

## Development Patterns

### 1. Async/Await for API Calls
Always use async/await pattern (not callbacks or `.then()`) for fetching exchange rates:
```javascript
async function fetchRates(baseCurrency) {
  try {
    const response = await fetch(`${API_URL}/${baseCurrency}`);
    const data = await response.json();
    return data.rates;
  } catch (error) {
    console.error('Failed to fetch rates:', error);
    return null;
  }
}
```

### 2. Separation of Concerns
- **converter.js**: Pure functions with no DOM or API calls
- **api.js**: Only fetch and parse API responses
- **main.js**: Only DOM manipulation and event coordination

### 3. Error Handling
- Network errors: Display user-friendly message, never expose raw errors
- Invalid input: Validate amount is positive number, handle empty fields
- API failures: Cache previous rates as fallback

### 4. Naming Conventions
- Functions: camelCase, verb-first (`fetchRates`, `convertAmount`)
- Constants: SCREAMING_SNAKE_CASE (`API_URL`, `DEFAULT_CURRENCY`)
- CSS classes: kebab-case (`.currency-input`, `.convert-btn`)

## Code Style Requirements
- **ES6+**: Use `const`/`let` (never `var`), arrow functions, template literals
- **Comments**: Explain "why", not "what" - code should be self-documenting
- **DRY**: Extract repeated DOM queries into functions
- **No globals**: All shared state in module-scoped objects or passed as parameters

## Testing Approach
- Test converter functions in browser console before integration
- Mock API responses during development (hardcode test data)
- Verify edge cases: zero amount, same currency, invalid amounts

## Common Pitfalls to Avoid
- ❌ Hardcoding exchange rates - rates change constantly
- ❌ Mixing DOM updates with calculation logic
- ❌ Ignoring decimal precision in currency calculations
- ❌ Fetching rates on every conversion click (cache for 1+ hour)

## Example: Adding New Currency
1. Update HTML `<select>` with currency code
2. Rates auto-populate from API (no hardcoding needed)
3. Converter works immediately - no logic changes required
