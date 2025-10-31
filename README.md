# Steps to configure neovim for use with Perl 

## Intended Audience
This is for Perl users who want to try Neovim (https://neovim.io/) but are confused by all the conflicting and outdated instructions found when searching the unversioned, non-semantic Web... and blowing off steam with harsh epithets. (^;

### Ingredients that you will use
* GNU/Linux terminal (or similar) with git, compiler, make, cmake &c (package build-essential is so-named for a reason)
* Neovim source code (to compile) 
* LazyVim source code
* nvim-lspconfig source code
* cpan / cpanm (to install PLS --Perl Language Server-- and Neovim::Ext ) 
                                                                                                                                                                 
                                                                                                                                                                 
# Steps                                                                                                                                                                 
                                                                                                                                                                                                                                                                                                                                                                                                                                                                        
## > Build a current, stable release of nvim

    compile Neovim 0.11 (it's 2025... your OS package is probably out of date) 
    build neovim from source _ https://github.com/neovim/neovim.git
    git clone https://github.com/neovim/neovim.git
    cd neovim
    git checkout stable
    make CMAKE_BUILD_TYPE=Release

### Install in your $HOME directory or use sudo to install elsewhere

    make CMAKE_BUILD_TYPE=Release CMAKE_INSTALL_PREFIX=$HOME/local/nvim install
    make CMAKE_BUILD_TYPE=Release CMAKE_INSTALL_PREFIX=/opt/bin/nvim install

### If you don't know where the directory ~/.config/ is, you might just be using a Redmond OS, so...

    run nvim
    use command ":set runtimepath?" to confirm the .config/nvim path

## > Install lazyvim

### Note: Be aware that you are always installing neovim configuration artifacts in ~/.config/nvim/

    git clone https://github.com/LazyVim/starter /.config/nvim/
    rm -rf /.config/nvim/.git
    run command nvim. lazyvim will perform updates.
    press Q after lazyvim has finished updating.
    confirm: main nvim screen shows LAZYVIM logo.
    quit nvim (that's :q for newbies)

## > Install nvim-lspconfig definitions

    git clone https://github.com/neovim/nvim-lspconfig ~/.config/nvim/pack/nvim/start/nvim-lspconfig

## > Install Perl kit

    cpanm PLS (source code: https://github.com/FractalBoy/perl-language-server)
    cpanm Neovim::Ext (install without testing to avert error, e.g. cpanm -n )

### See perldoc PLS for details about available configuration parameters.

    The $PATH variable should provide access to pls. Perl Critic integration will be turned off by default.

## > Append the following line to the Neovim config file init.lua:

    vim.lsp.enable('perlpls')

## > Run command nvim. In the editor, run command:

    :TSInstall perl

## > Open a file and explore using Neovim! 

### LazyVim makes things easy. Some handy commands:
    zc => fold a section of code
    zo => unfold a section of code
    :h => help
    :q => quit
                                                                                                                                                           
