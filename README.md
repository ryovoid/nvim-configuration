# nvim-configuration

## Quick Setup

Clone this repository directly into your Neovim configuration directory (no need to clone elsewhere and move files manually):

### Linux / macOS

```bash
git clone https://github.com/ryovoid/nvim-configuration.git ~/.config/nvim
```

If you already have an existing Neovim config, back it up first:

```bash
mv ~/.config/nvim ~/.config/nvim.bak
git clone https://github.com/ryovoid/nvim-configuration.git ~/.config/nvim
```

### Windows (PowerShell)

```powershell
git clone https://github.com/ryovoid/nvim-configuration.git "$env:LOCALAPPDATA\nvim"
```

Then launch `nvim` `lazy.nvim` will automatically install plugins on first startup.
