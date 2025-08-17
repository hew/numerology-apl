# Numerology in APL 🔮

Beautiful, mathematical implementations of sacred numerology systems in APL (A Programming Language).

```apl
∇ The Universal Algorithm of Sacred Numbers ∇
{⍵≤9:⍵ ⋄ ∇+/10⊥⍣¯1⊢⍵}         ⍝ Pythagorean digital root
{+/⍵⍳⍨'ABCDEFGHIJKLMNOPQRSTUVWXYZ'}  ⍝ Gematria summation
{⌊/⍵∘.|⍵}                       ⍝ Sacred geometry GCD
{⍵[⍋⍵⍳⍵]}∘{⍵/⍨~⍵∊' '}         ⍝ Enochian letter ordering
{+/⍵×⍳≢⍵}                       ⍝ Chaldean weighted sum
{27|⌊13.333÷⍨⍵+9}              ⍝ Vedic nakshatra calculation
{60 60⊥⍵[2 4]}                 ⍝ BaZi sexagenary cycle
{|⍺-⍵}≤○÷36                     ⍝ Western astrology aspects
{⍵[;⍵[⍵⍳⌊/⍵;]]}                ⍝ Sepharial degree meanings
{(⍳⍵)⌽⍵ ⍵⍴⍳⍵*2}                ⍝ Agrippa magic squares
{⍵⌷'שכינהמטטרוןרזיאלצפקיאל'}   ⍝ Abramelin angel hierarchy
{22|+/⍵}                        ⍝ Eliphas Levi tarot mapping
{⍵⊃(93 156 418 666 777 888)}   ⍝ Liber777 thelemic numbers
{(1+√5)÷2}×⍵                    ⍝ Plato golden ratio
```

## What is APL?

APL is a mathematical notation and programming language that excels at expressing algorithms in their purest mathematical form. Created in the 1960s by Kenneth Iverson, it uses special symbols to represent operations, making complex calculations readable as mathematical expressions.

## Systems Implemented

Each directory contains APL implementations of a different numerological tradition:

### Western Traditions
- **`pythagorean/`** - Greek mathematical mysticism, digital roots, letter values
- **`chaldean/`** - Ancient Babylonian compound numbers (10-52)
- **`plato/`** - Sacred geometry, golden ratio, perfect numbers

### Eastern Systems  
- **`vedic/`** - Indian lunar mansions (nakshatras) and planetary periods
- **`bazi/`** - Chinese Four Pillars of Destiny, sexagenary cycles
- **`gematria/`** - Hebrew, Greek, and English letter-number correspondences

### Medieval & Renaissance
- **`agrippa/`** - Heinrich Cornelius Agrippa's planetary magic squares
- **`abramelin/`** - Sacred word squares and angelic hierarchies
- **`sepharial/`** - Walter Gorn Old's degree symbolism

### Modern Esoteric
- **`enochian/`** - Dr. John Dee's angelic language values
- **`eliphas_levi/`** - Alphonse Louis Constant's tarot correspondences
- **`liber777/`** - Aleister Crowley's complete qabalah system

## Example: Pythagorean Life Path

```apl
⍝ Calculate life path number from birthdate
LifePath ← {
    ⍝ Input: year month day as vector [1990 6 15]
    digits ← 10⊥⍣¯1⊢+/⍵
    DigitalRoot digits
}

⍝ Digital root (reduce to single digit unless master number)
DigitalRoot ← {
    ⍵∊11 22 33: ⍵     ⍝ Master numbers
    ⍵≤9: ⍵           ⍝ Single digit
    ∇+/10⊥⍣¯1⊢⍵      ⍝ Sum digits and recurse
}

⍝ Example usage:
LifePath 1990 6 15  ⍝ Returns: 4
```

## Running APL Code

### Online Interpreters
- [TryAPL](https://tryapl.org) - Dyalog APL in your browser
- [NGN APL](https://ngn.bitbucket.io/apl.html) - Lightweight interpreter
- [RIDE](https://www.dyalog.com/ride.htm) - Full IDE

### Local Installation
```bash
# macOS/Linux
brew install dyalog

# Or download from:
# https://www.dyalog.com/download.htm
```

## Contributing 🤝

We welcome contributions! APL might look intimidating at first, but it's beautiful once you understand it.

### Ways to Contribute

1. **Add New Systems** - Implement other numerological traditions
2. **Improve Algorithms** - Optimize or clarify existing implementations
3. **Documentation** - Add explanations and examples
4. **Visualizations** - Create APL-based charts and diagrams
5. **Testing** - Add test cases for calculations

### Learning APL

New to APL? Start here:
- [APL Wiki](https://aplwiki.com) - Comprehensive resource
- [Mastering Dyalog APL](https://www.dyalog.com/mastering-dyalog-apl.htm) - Free book
- [APL Cart](https://aplcart.info) - Searchable idiom collection
- [APL Orchard](https://apl.chat) - Community chat room

### Code Style

- Use descriptive function names
- Add comments explaining the mathematical concept
- Keep functions pure (no side effects)
- Show example usage with actual values

### Submission Process

1. Fork the repository
2. Create a feature branch
3. Add your APL implementation
4. Include examples and documentation
5. Submit a pull request

## Mathematical Beauty

APL reveals the mathematical elegance underlying these ancient systems. Each tradition, though culturally distinct, shares patterns that become visible when expressed in mathematical notation.

For example, many systems use digital roots:
```apl
{⍵≤9:⍵ ⋄ ∇+/10⊥⍣¯1⊢⍵}  ⍝ Universal pattern across cultures
```

## License

MIT - Use freely in your projects!

## Resources

- [Main Numerology Calculator](https://github.com/hew/numerology-calculator)
- [APL Wiki - Numerology](https://aplwiki.com/wiki/Numerology)
- [Historical Texts](docs/sources.md)

---

**"Mathematics is the alphabet with which God has written the universe."** - Galileo

Made with ❤️ and ⍵ by numerology enthusiasts