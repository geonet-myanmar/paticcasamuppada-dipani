# Contributing to Paṭiccasamuppāda-dīpanī

🙏 Thank you for your interest in contributing to this project! This digital resource aims to make profound Buddhist teachings accessible to people worldwide.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Getting Started](#getting-started)
- [Contribution Guidelines](#contribution-guidelines)
- [Style Guide](#style-guide)
- [Translation Guidelines](#translation-guidelines)
- [Pāli Romanization Guide](#pāli-romanization-guide)
- [Pull Request Process](#pull-request-process)

## Code of Conduct

This project follows Buddhist principles of respect, compassion, and mindfulness. All contributors are expected to:

- Be respectful and considerate in all interactions
- Maintain the integrity and accuracy of Buddhist teachings
- Avoid divisive speech or sectarian bias
- Focus on the benefit of all beings
- Accept constructive feedback gracefully
- Help create a welcoming environment for all

### Our Commitment

We are committed to providing a welcoming and inspiring environment for all, regardless of:
- Background or tradition (Theravāda, Mahāyāna, Vajrayāna, secular, etc.)
- Level of Buddhist knowledge (beginner to scholar)
- Technical skill level
- Language or nationality
- Age, gender, or any other personal characteristic

## How Can I Contribute?

### 🌍 Translations

Help translate the content into other languages:
- Burmese (မြန်မာ)
- Sinhala (සිංහල)
- Chinese (中文)
- Vietnamese (Tiếng Việt)
- Japanese (日本語)
- Korean (한국어)
- And others!

**Requirements:**
- Native or fluent speaker of target language
- Understanding of Buddhist terminology
- Familiarity with Pāli romanization standards
- Commitment to accuracy over literary style

### 📝 Content Improvements

- Fix typos or grammatical errors
- Improve clarity of explanations
- Add helpful examples or analogies
- Expand sections that need more detail
- Verify accuracy of Buddhist terminology

### 🎨 Design Enhancements

- Improve responsive design
- Enhance accessibility (WCAG compliance)
- Add visual diagrams or illustrations
- Optimize performance
- Improve print styles

### 🐛 Bug Reports

Report issues with:
- Display problems
- Broken links
- Incorrect content
- Mobile compatibility issues
- Browser-specific problems

### 💡 Feature Requests

Suggest new features like:
- Audio pronunciations
- Interactive quizzes
- Bookmark functionality
- Note-taking features
- Dark mode
- PDF export

### 📚 Documentation

- Improve README or other docs
- Add usage examples
- Create tutorials
- Write study guides
- Develop teaching materials

## Getting Started

### Prerequisites

- A GitHub account
- Basic knowledge of Git (or willingness to learn)
- For code contributions: HTML, CSS, JavaScript knowledge
- For translations: Proficiency in target language and Buddhist terminology

### Setup

1. **Fork the repository**
   - Click the "Fork" button at the top right of the repository page

2. **Clone your fork**
   ```bash
   git clone https://github.com/YOUR-USERNAME/paticcasamuppada-dipani.git
   cd paticcasamuppada-dipani
   ```

3. **Create a branch**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/your-bug-fix
   # or
   git checkout -b translation/language-code
   ```

4. **Make your changes**
   - Edit files as needed
   - Test thoroughly in multiple browsers

5. **Commit your changes**
   ```bash
   git add .
   git commit -m "Brief description of your changes"
   ```

6. **Push to your fork**
   ```bash
   git push origin your-branch-name
   ```

7. **Create a Pull Request**
   - Go to your fork on GitHub
   - Click "New Pull Request"
   - Describe your changes clearly

## Contribution Guidelines

### General Principles

1. **Accuracy First**: Buddhist teachings must be presented accurately
2. **Respect Tradition**: Maintain respect for the original text and tradition
3. **Clear Communication**: Write clear commit messages and PR descriptions
4. **Test Thoroughly**: Test all changes before submitting
5. **One Change Per PR**: Keep pull requests focused on a single improvement

### Content Guidelines

#### For Text Changes

- Maintain formal, respectful tone
- Verify Buddhist terminology against authoritative sources
- Include sources for any new information
- Preserve the scholarly nature of the original work
- Keep translations faithful to the original meaning

#### For Technical Changes

- Follow existing code style and structure
- Maintain responsive design principles
- Ensure cross-browser compatibility (Chrome, Firefox, Safari, Edge)
- Test on mobile devices
- Keep the page lightweight (no heavy dependencies)
- Maintain accessibility standards

### Buddhist Terminology Standards

#### Pāli Terms
- Always italicize: *viññāṇa*, *saṅkhāra*
- Use proper diacritics: ā, ī, ū, ṁ, ñ, ṭ, ḍ, ṇ, ḷ
- Be consistent with romanization system (see Pāli Guide)

#### Thai Terms
- Use proper Thai script for Thai language content
- Ensure correct tone marks and vowel positioning
- Verify terminology against Thai Tipiṭaka standards

#### English Translations
- Use established English equivalents when available
- Provide Pāli terms in parentheses for key concepts
- Be consistent across the entire document

## Style Guide

### HTML

```html
<!-- Use semantic HTML5 -->
<section class="section">
    <h2 class="section-title">Title Here</h2>
    <p>Content here...</p>
</section>

<!-- Proper use of Pāli terms -->
<p>The <span class="pali">viññāṇa</span> (consciousness) arises...</p>
```

### CSS

```css
/* Follow existing naming conventions */
.section-title {
    font-family: 'Noto Serif Thai', serif;
    color: var(--burgundy);
}

/* Use CSS variables for colors */
:root {
    --gold: #C4A962;
    --burgundy: #5C1F1F;
}
```

### JavaScript

```javascript
// Use clear, descriptive function names
function toggleLanguage() {
    // Clear comments
    currentLang = currentLang === 'thai' ? 'english' : 'thai';
    // Rest of code...
}
```

### Markdown

```markdown
# Use proper heading hierarchy

## Second level

### Third level

- Use bullet points for lists
- Keep lines under 100 characters when possible

**Bold** for emphasis
*Italic* for Pāli terms
`Code` for technical terms
```

## Translation Guidelines

### Starting a Translation

1. **Announce Your Intent**
   - Open an issue titled "Translation: [Language Name]"
   - Check if someone is already working on it

2. **Create Your Branch**
   ```bash
   git checkout -b translation/language-code
   # Example: translation/zh-CN for Simplified Chinese
   ```

3. **Translation Structure**
   - Create a new `<div id="language-code">` section
   - Copy the Thai or English structure
   - Translate section by section
   - Preserve all HTML tags and classes

4. **Language Toggle**
   - Add your language to the toggle button
   - Update JavaScript to handle new language
   - Test switching between all languages

### Translation Best Practices

#### Do:
- ✅ Translate the meaning, not word-for-word
- ✅ Preserve Pāli terms in original form
- ✅ Use standard Buddhist terminology in your language
- ✅ Maintain formal, respectful tone
- ✅ Include proper attributions
- ✅ Test with native speakers if possible

#### Don't:
- ❌ Translate Pāli technical terms
- ❌ Add personal interpretations
- ❌ Change the meaning or emphasis
- ❌ Use colloquial or casual language
- ❌ Omit sections without discussion

### Example Translation Structure

```html
<!-- Chinese Translation Example -->
<div id="chinese" class="lang-section">
    <section class="section">
        <h2 class="section-title">缘起十二支</h2>
        <p>
            <span class="pali">Paṭiccasamuppāda</span>（缘起）是佛陀关于
            因缘法则的教导...
        </p>
    </section>
</div>
```

## Pāli Romanization Guide

This project uses the standard Velthuis/scholarly romanization system.

### Vowels
- Long vowels: ā, ī, ū (with macron)
- Short vowels: a, i, u (no macron)

### Special Consonants
- ṅ (velar nasal) - as in *saṅgha*
- ñ (palatal nasal) - as in *paññā*
- ṭ (retroflex t) - as in *paṭiccasamuppāda*
- ḍ (retroflex d) - as in *upādāna*
- ṇ (retroflex n) - as in *viññāṇa*
- ṁ (niggahīta) - as in *saṅkhāraṁ*
- ḷ (retroflex l) - rarely used

### Common Terms
| Pāli | Common Misspelling | Correct |
|------|-------------------|---------|
| Viññāṇa | Vinnana, Vijñāna | viññāṇa |
| Saṅkhāra | Sankhara, Samskāra | saṅkhāra |
| Nibbāna | Nirvana, Nibbana | nibbāna |
| Dhamma | Dharma, Damma | dhamma |

### Tools for Diacritics

**Online:**
- [Pali Text Society Converter](http://www.palitext.com/)
- [SuttaCentral Converter](https://suttacentral.net/)

**Keyboard:**
- Windows: WinCompose or US-International keyboard
- Mac: Option key combinations
- Linux: Compose key
- All: Copy from this guide

## Pull Request Process

### Before Submitting

- [ ] Test on multiple browsers (Chrome, Firefox, Safari)
- [ ] Test on mobile devices
- [ ] Verify all links work
- [ ] Check for typos and grammatical errors
- [ ] Ensure Pāli diacritics are correct
- [ ] Verify Buddhist terminology accuracy
- [ ] Update relevant documentation

### PR Title Format

```
[TYPE] Brief description

Examples:
[FIX] Correct Pāli romanization in section 3
[FEATURE] Add dark mode toggle
[TRANSLATION] Add Chinese translation
[DOCS] Update README with new features
[STYLE] Improve mobile responsiveness
```

### PR Description Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Translation
- [ ] Documentation
- [ ] Design improvement

## Testing
Describe how you tested these changes

## Screenshots (if applicable)
Add screenshots for visual changes

## Checklist
- [ ] Code follows style guidelines
- [ ] Changes tested on multiple browsers
- [ ] Documentation updated
- [ ] Pāli terms verified
- [ ] No breaking changes
```

### Review Process

1. **Automated Checks** (if implemented)
   - HTML validation
   - Link checking
   - Style linting

2. **Maintainer Review**
   - Content accuracy
   - Code quality
   - Buddhist terminology
   - Design consistency

3. **Community Feedback** (for major changes)
   - Open discussion period
   - Address concerns
   - Make requested changes

4. **Approval and Merge**
   - Maintainer approval required
   - Squash and merge for clean history

## Recognition

Contributors will be acknowledged in:
- README.md contributors section
- Project website (if implemented)
- Release notes for significant contributions

## Questions?

- Open an issue for questions
- Tag with `question` label
- Be specific about what you need help with

## Resources

### Buddhist Studies
- [Access to Insight](https://www.accesstoinsight.org/)
- [SuttaCentral](https://suttacentral.net/)
- [Dhamma Wiki](https://dhammawiki.com/)

### Pāli Language
- [Pali Text Society](http://www.palitext.com/)
- [Pali-English Dictionary](https://suttacentral.net/define/)

### Technical
- [MDN Web Docs](https://developer.mozilla.org/)
- [W3C Accessibility](https://www.w3.org/WAI/)

---

## May Your Contributions Benefit Many

> **Bahūnaṁ hitāya, bahūnaṁ sukhāya**  
> For the welfare of many, for the happiness of many

Thank you for helping preserve and share these precious teachings! 🙏

**Sadhu! Sadhu! Sadhu!**

---

*Last updated: December 2024*
