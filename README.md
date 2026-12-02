# MinuxKey Homebrew tap

[MinuxKey](https://github.com/mrkhoa99/minuxkey) is a Vietnamese input method (Telex and VNI)
for macOS 13 or later.

```bash
brew install --cask mrkhoa99/tap/minuxkey
```

Then add MinuxKey once in System Settings → Keyboard → Text Input → Input Sources (Homebrew
prints the steps). `brew upgrade` updates it; `brew uninstall --cask minuxkey` removes it
(`--zap` also removes its settings).

MinuxKey's release workflow updates this repository. To change the cask, edit
`packaging/homebrew/minuxkey.rb.in` in https://github.com/mrkhoa99/minuxkey instead.
