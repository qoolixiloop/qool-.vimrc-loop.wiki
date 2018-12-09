<h1 align="center"> qool-.vimrc-loop.wiki </h1>
<h2 align="center"> How my '.VIMRC' Configuration works </h2>


### 💖 Welcome Dear Friend!  
> You are visiting the qoolixiloop **.vimrc Wiki**. Please read on, if you like to find out, how you can profit from it.  
> Enjoy!  
> :sparkles:


### ⏳ TL;DR 
> The next section shows images and comments of my .vimrc file. And the subsequent section contains my .vimrc file in text form. Once open the Browser's search functionality can be used to search for keywords.  


### 📚 My .vimrc configuration file with comments 
>
> <details>
> <summary>📖  please click here to open the  </summary>
> 📚
>
> <details>
> <summary>📖  vim-plug plugin manager and plugin installation </summary>
> 📚
>
> **Vim-plug plugin manager:** easy to use, works perfectly.  
> **Syntastic:** handles syntax checks, but needs additional software for each language. I use it together with shellcheck for bash scripts, which is indispenable.  
> **Javacomplete2:** Java IDE, provides intellisense and code completion, the only plugin that worked for me, with a Python 3 compiled Vim version.  
> **Vim-fugitive:** git wrapper, but I don't use it, I still prefer the shell and my own git wrapper bash scripts.  
> **Python-mode:** Python IDE, provides intellisense, code completion, jump to definition.  
> **Vim-Carbon-Now-Sh:** makes nice imagages of my code in many programming languages.  
>
> ![plugin manager][1]
>
> 📚
> </details>
>
> <details>
> <summary>📖  self written plugins </summary>
> 📚
>
> Key bindings to call my own simple functions in my own plugin folder.
>
> ![self written plugins][2]
>
> 📚
> </details>
>
> <details>
> <summary>📖  plugin powerline </summary>
> 📚
>
> Powerline plugin provides status line for vim, tmux, ... Useful because each mode in Vim has its own color. I do not use it for tmux.
>
> ![powerline][3]
>
> 📚
> </details>
>
> <details>
> <summary>📖  color scheme  </summary>
> 📚
>
> My favorite color scheme is desert256. Not so bright like others, protects my eyes.  
>
> ![color scheme ][4]
>
> 📚
> </details>
>
> <details>
> <summary>📖  plugin netrw  </summary>
> 📚
>
> Netrw is vim's default file manager. I open all files with netrw. It has some very useful commands like: `c` to change working directory, `t` to open a file in a new tab, `D` to delete a file or  `R` to move or rename a file.  
>
> ![netrw][5]
>
> 📚
> </details>
>
> <details>
> <summary>📖  key bindings: doing stuff in wrong mode </summary>
> 📚
>
> Mainly used to do normal mode commands in insert mode and insert mode commands in normal mode.
>
> ![own key bindings][6]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  own key bindings </summary>
> 📚
>
> Here the redefinition of the arrow keys to move normally in wrapped lines is key. Without this it becomes very difficult to be productive with Vim. I never understood, why this isn't the default behaviour. What I frequently use is to toggle line numbers, line wrapping and to make invisible characters visible. E.g. in python or markdown, tabs, or trailing spaces and newlines have an important meaning.  
>
> ![own key bindings][71]  
> ![own key bindings][72]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  own functions for key bindings </summary>
> 📚
>
> This is just a function in Vimscript to toggle Vim's window size. Normally, such code should be moved to the own plugin folder in ~/.vim folder.  
>
> ![key binding functions][8]
>
> 📚
> </details>
>
> <details>
> <summary>📖  own ex-commands </summary>
> 📚
>
> This command is quite useful to see the changes made since last save to the file. Even though I normally just use `:w !diff % -` for a quick check.  
>
> ![own ex-commands][9]
>
> 📚
> </details>
>
> <details>
> <summary>📖  filetype plugin indent on </summary>
> 📚
>
> Used for filetype recogintion and indentation.  
>
> ![filetype plugin indent on][10]
>
> 📚
> </details>
>
> <details>
> <summary>📖  save manual view </summary>
> 📚
>
> This function is indispensable. It saves the manual foldings for each file in the folder ~/vim/view. Without this function, they would be lost after closing the buffer/file.  
>
> ![save manual view][11]
>
> 📚
> </details>
>
> <details>
> <summary>📖  Vimscript filetype settings </summary>
> 📚
>
> These are some settings for vimscript files. Mainly folding methods.  
>
> ![Vimscript filetype settings][12]
>
> 📚
> </details>
>
> <details>
> <summary>📖  Python filetype settings </summary>
> 📚
>
> These are a whole bunch of settings for python files.  
>
> ![Python filetype settings][13]
>
> 📚
> </details>
>
> <details>
> <summary>📖  Java filetype settings </summary>
> 📚
>
> These are settings for java files. Just a method.  
>
> ![Java filetype settings][14]
>
> 📚
> </details>
>
> <details>
> <summary>📖  Bash filetype settings </summary>
> 📚
>
> These are settings for bash scrips. Mainly about folding methods.  
>
> ![Bash filetype settings][15]
>
> 📚
> </details>
>
> <details>
> <summary>📖  set options </summary>
> 📚
>
> This is a list of settings that can be changed. Most of them are commented and kept in default mode. Here last one is essential to move normally in wrapped lines, with the arrow keys. Set listchars is important as well and used with a key binding to toogle invisible characters, like tabs, trailing spaces and newlines.  
>
> ![set options][16]
>
> 📚
> </details>
>
> <details>
> <summary>📖  highlight cursorline </summary>
> 📚
>
> Syntax highlighting is key, and the last line creates a nice cursor line with some filetypes.  
>
> ![highlight cursorline][17]
>
> 📚
> </details>
>
> <details>
> <summary>📖  indentation and tab to space </summary>
> 📚
>
> This defines the indentation depth. I prefer 2 spaces. And also set one tab
> equal to two spaces.  
>
> ![indentation and tab to space][18]
>
> 📚
> </details>
>
> <details>
> <summary>📖  wildmenu settings </summary>
> 📚
>
> The wildmenu shows up when typing in the vim command line and pressing the tab-key. It uses Vims word completion and shows all possibilities in the wildmenu status line.  
>
> ![wildmenu settings][19]
>
> 📚
> </details>
>
> <details>
> <summary>📖  plugin javacomplete </summary>
> 📚
>
> Some necessary settings for javacomplete plugin. Because my Vim is only compiled with Python 3, it didn't work properly. Javacomplete2 does. Not sure whether these instructions are also needed for Javacomplete2.  
>
> ![plugin java complete][20]
>
> 📚
> </details>
>
> <details>
> <summary>📖  set document title in tmux and vim status line </summary>
> 📚
>
> This was an attempt to set the document title in the tmux and vim status lines. The powerline plugin can do this much better. But since I don't use powerline for Tmux, its still useful there.  
>
> ![set document title][21]
>
> 📚
> </details>
>
> <details>
> <summary>📖  plugin python mode </summary>
> 📚
>
> Settings and keybindings of commands for the python-mode plugin. 
>
> ![plugin python mode][22]
>
> 📚
> </details>
>
> <details>
> <summary>📖  Vimman man-page viewer </summary>
> 📚
>
> Might be useful, but I actually still access the man pages directly from the shell. I couldn't see a benefit from reading them in vim.
>
> ![vimman man-page viewer][23]
>
> 📚
> </details>
>
> <details>
> <summary>📖  Grip markdown preview in Browser </summary>
> 📚
>
> This is a key-binding to start Grip markdown preview. Grip is a must, when writing GitHub flavoured markdown code in vim, because it shows the page in a Browser tab. Not perfect, but good enough, and much better than commiting and pushing the page to GitHub to see a preview. I never used this key binding because Grip runs already for month in its own Tmux pane.  
>
> ![grip markdown preview][24]  
>
> 📚
> </details>
>
> <details>
> <summary>📖  autosave and autoreload all buffers </summary>
> 📚
>
> This prevents from having many unsaved buffers, which usually would lead to swap files complaining, if one makes a pull from Github. Autosave when moving to another tab works fine. But if autoreload is working when the current file is edited from outside is not quite clear.  
>
> ![autosave and autoreload all buffers][25]
>
> 📚
> </details>
>
>
> 📚
> </details>


### 📎 My .vimrc in text form
>
> <details>
> <summary>📖  show me the .vimrc configuration file in text form </summary>
> 📎
>
> ```vimscript
> " =============================================================================
> " Vim configuration ~/.vimrc
> " =============================================================================
> " Author       Roland Benz, Zurich, Switzerland
> " Date         9. Dec. 2018
> " Folding      'zM' to close all folds of this file
> "              'za' to toggle foldings
> " -----------------------------------------------------------------------------
> 
> " Plugin manager 'vim-plug' ----------------------------------------------- {{{
> " -----------------------------------------------------------------------------
> call plug#begin('~/.vim/plugged')
> " Plugins here ----->>>>
> Plug 'mhinz/vim-startify'             "NOTE: Get the latest updates via github:
>                                       "https://github.com/mhinz/vim-startify 
> Plug 'scrooloose/syntastic'           "For the latest version version https://
>                                       "github.com/scrooloose/syntastic
> "Plug 'vim-scripts/javacomplete'      "https://github.com/vim-scripts/
>                                       "javacomplete (buggy)
> Plug 'artur-shaik/vim-javacomplete2'  "https://github.com/artur-shaik/
>                                       "vim-javacomplete2
> Plug 'vim-scripts/ScrollColors'       "https://github.com/vim-scripts/
>                                       "ScrollColors
> Plug 'vim-scripts/Colour-Sampler-Pack' "https://github.com/vim-scripts/
>                                       "Colour-Sampler-Pack
> Plug 'tpope/vim-fugitive'             "https://github.com/tpope/vim-fugitive
> Plug 'sjl/gundo.vim'                  "https://github.com/sjl/gundo.vim (error:
>                                       "requires Vim to be compiled with Py2.4+)
> Plug 'python-mode/python-mode', { 'branch': 'develop' } "https://github.com/
>                                       "python-mode/python-mode
> Plug 'kristijanhusak/vim-carbon-now-sh' "https://github.com/kristijanhusak/
>                                         "vim-carbon-now-sh"
> call plug#end()
> " -----------------------------------------------------------------------------
> " }}}
> 
> " Self written "plugins" in folder .vim/own_plugs-------------------------- {{{
> " -----------------------------------------------------------------------------
> source /home/benzro/.vim/own_plugs/vim_un_comment.vim
> source /home/benzro/.vim/own_plugs/grep_operator.vim
> source /home/benzro/.vim/own_plugs/vim_helper_functions.vim
> source /home/benzro/.vim/own_plugs/build.vim
> " -----------------------------------------------------------------------------
> " }}}
> 
> " Plugin "powerline" ------------------------------------------------------ {{{
> " 30.10.2018: added powerline plugin (see also .bashrc, .tmux.conf)
> " sudo apt install powerline
> " -----------------------------------------------------------------------------
> python3 from powerline.vim import setup as powerline_setup
> python3 powerline_setup()
> python3 del powerline_setup
> set rtp+=/usr/share/powerline/bindings/vim/
> " Always show statusline
> set laststatus=2
> " Use 256 colours (Use this setting only if your terminal supports 256 colours)
> set t_Co=256
> " }}}
> 
> " Colour scheme ----------------------------------------------------------- {{{
> " -----------------------------------------------------------------------------
> " set colorscheme
> colorscheme desert256
> "colorscheme 256-jungle
> "colorscheme molokai
> " -----------------------------------------------------------------------------
> " }}}
> 
> " Plugin "netrw" ---------------------------------------------------------- {{{
> " netrw: integrated file browser 
> " :Explore (current window), 
> " :Vexplore (new vertical), 
> " :Sexeplore (new horizontal) 
> " -----------------------------------------------------------------------------
> let g:netrw_banner = 0          " bannner? 0:no 1:yes
> let g:netrw_liststyle = 3       " list style? 1: 2: 3:tree 4
> "let g:netrw_browse_split = 4   " open new files in split window? 
>                                 "0:same window (default) 1:hsplit 2:vsplit 
>                                 "3:newtab 4:previous 
> "let g:netrw_altv = 1           " where to split new window? 0:left 1:right
> "let g:netrw_winsize = 25       " explore width? in per cent
> "augroup ProjectDrawer          " autogroup name for file browser
> "  autocmd!                     
> "  autocmd VimEnter * :Vexplore " make vertical split and open netrw
> "augroup END
> " -----------------------------------------------------------------------------
> " }}}
> 
> " Key bindings for doing stuff in wrong mode------------------------------- {{{
> " normal mode: backspace deletion, empty space, carrige return, new empty line
> " visual mode: move to insert mode, copy and move to insert mode
> " insert mode: move to all three visual modes, 
> " insert mode: copy words or lines to clipboar and return, paste from clipboar
> " insert mode: undo last entry, delete line
> "------------------------------------------------------------------------------
> 
> " N: make backspace key work in normal mode
> nnoremap <leader><BS> X
> 
> " N: make space key work in normal mode
> nnoremap <leader><space> i<space><esc>
> 
> " N: make return key work in normal mode
> nnoremap <leader><return> i<CR><esc>
> 
> " N: add newline below in normal mode
> nnoremap <leader>o $a<CR><esc>
> 
> " V: move from visual mode into insert mode
> vnoremap <leader>i <esc><esc>i
> 
> " V: copy from visual mode and go into insert mode
> vnoremap <leader>y "+yi
> 
> " V: cut from visual mode and go into insert mode
> vnoremap <leader>d "+di
> 
> " I: move from insert into visual mode
> inoremap <leader><leader>v <esc>lv
> inoremap <leader><leader><S-v> <esc>l<S-v>
> inoremap <leader><leader><C-v> <esc>l<C-v>
> 
> " I: copy whole words in insert mode to clipboard
> inoremap <leader><leader>w <esc>llbve"+y<esc>i
> inoremap <leader><leader>ww <esc>llbvee"+y<esc>i
> inoremap <leader><leader>www <esc>llbveee"+y<esc>i
> inoremap <leader><leader>wwww <esc>llbveeee"+y<esc>i
> inoremap <leader><leader>wwwww <esc>llbveeeee"+y<esc>i
> inoremap <leader><leader>wwwwww <esc>llbveeeeee"+y<esc>i
> 
> " I: copy whole lines in insert mode to clipboard
> inoremap <leader><leader>q <esc><S-v>"+y<esc>i
> inoremap <leader><leader>qq <esc><S-v>j"+y<esc>i
> inoremap <leader><leader>qqq <esc><S-v>jj"+y<esc>i
> inoremap <leader><leader>qqqq <esc><S-v>jjj"+y<esc>i
> inoremap <leader><leader>qqqqq <esc><S-v>jjjj"+y<esc>i
> inoremap <leader><leader>qqqqqq <esc><S-v>jjjjj"+y<esc>i
> 
> " I: cut line in insert mode to clipboard
> inoremap <leader><leader>dd <esc><S-v>"+y<esc>dd<esc>i
> 
> " I: paste in insert mode
> inoremap <leader><leader>e <esc>"+p<esc>i
> 
> " I: undo in insert mode
> inoremap <leader><leader>u <esc>u<esc>i
> "------------------------------------------------------------------------------
> " }}}
> 
> " Own key bindings--------------------------------------------------------- {{{
> " left: key combination
> " right: called command
> " ! (do toggle); ? (show value);
> " <C-o> in insert mode let's you type ":" to access command line
> " -----------------------------------------------------------------------------
> 
> " define leader key
> let mapleader = "-"
> 
> " toggle :set wrap; (wr)ap
> nnoremap <leader>wr :set wrap! wrap?<CR>
> 
> " toggle :set list and :set listchars to set nolist; (n)ot (v)isible
> nnoremap <leader>nv :set list! list?<CR>
> 
> " toggle :set numbers; (n)umbe(r)
> nnoremap <leader>nr :set nonumber! number?<CR>
> 
> " toggle Gundo Plugin 
> " (error: requires Vim to be compiled with Python 2.4+) 
> nnoremap <leader><F7> :GundoToggle<CR>
> 
> " comment and uncomment (in visual mode highlight blocks)
> vnoremap <leader>cc :call Comment()<CR>
> vnoremap <leader>cx :call Uncomment()<CR>
> 
> " change vim window directory to buffer's path 
> " (all windows within one tmux window)
> " % gives the name of the current file, 
> " %:p gives its full path, and %:p:h gives its directory. 
> nnoremap <leader>cd :cd %:p:h<CR>:pwd<CR>
> 
> " change local window directory to buffer's path 
> " (only local window within one tmux window)
> " % gives the name of the current file, 
> " %:p gives its full path, and %:p:h gives its directory. 
> nnoremap <leader>lcd :lcd %:p:h<CR>:pwd<CR>
> 
> " Diff between buffer and file with bash diff command
> nnoremap <leader>di :w !diff % - <CR>
> 
> " Write and Source current Buffer
> nnoremap <leader>ws :w<CR>:so %<CR>
> 
> " VimScript: Write and Source and run current Buffers Main Function
> nnoremap <leader>wb :call Build()<CR>
> 
> " Maximize your current window pane and toogle back
> nnoremap <leader>tw :call MaximizeToggle()<CR>
> 
> " Grep
> " file: .vim/own_plugs/grep-operator.vim
> " :<c-u> starts command mode in visual mode
> nnoremap <leader>gr :set operatorfunc=GrepOperator<cr>g@
> vnoremap <leader>gr :<c-u>call GrepOperator(visualmode())<cr>
> 
> " hi (highlight) cursorline
> " after sourcing .vimrc manually, for some reason vim forgets this command
> nnoremap <leader>hc  :hi CursorLine cterm=NONE ctermbg=black ctermfg=NONE<cr>
> 
> " redefine j and k to move within wrapped lines
> " the condition is there to minimize unwanted side effects.
> " it reads: only redefine if count is 0
> " count: An optional number that may precede a command to multiply 
> " or iterate the command. 
> "nnoremap <expr> j v:count ? 'j' : 'gj'
> "nnoremap <expr> k v:count ? 'k' : 'gk'
> 
> " redefine Arrow Keys to move within wrapped lines
> nnoremap <Down> gj
> nnoremap <Up> gk
> inoremap <Down> <C-o>gj
> inoremap <Up> <C-o>gk
> 
> " Plugin: CarbonNowSh
> " select code in visual mode and call command :CarbonNowSh
> " This opens your Browser and sends the code to CarbonNowSh website
> " there it creates a picture with nice syntax highlighting 
> vnoremap <F5> :CarbonNowSh<CR>
> " -----------------------------------------------------------------------------
> " }}}
> 
> " Own helper function for own key bindings -------------------------------- {{{
> " functions can also be moved to .vim/own_plugs 
> " and path in mapping changed accordingly
> " -----------------------------------------------------------------------------
> 
> " Maximize your current window pane and toogle back
> " no clue how it works
> function! MaximizeToggle()
>   if exists("s:maximize_session")
>     exec "source " . s:maximize_session
>     call delete(s:maximize_session)
>     unlet s:maximize_session
>     let &hidden=s:maximize_hidden_save
>     unlet s:maximize_hidden_save
>   else
>     let s:maximize_hidden_save = &hidden
>     let s:maximize_session = tempname()
>     set hidden
>     exec "mksession! " . s:maximize_session
>     only
>   endif
> endfunction
> " -----------------------------------------------------------------------------
> " }}}
> 
> " Own "ex-commands" ------------------------------------------------------- {{{
> "------------------------------------------------------------------------------
> " Compares current buffer with original file (before saved :w)
> " Command :DiffOrig opens Scratch Window (file) and Buffer Window
> " Command :DiffOff or quit the Scratch Window with :q 
> command! DiffOrig vert new | set bt=nofile | r # | 0d_ |
>       \ diffthis | wincmd p | diffthis
> "------------------------------------------------------------------------------
> " }}}
> 
> " Filetype Plugin Indent--------------------------------------------------- {{{
> " benzro: "filetype plugin indent on" is like a combination of these commands
> "------------------------------------------------------------------------------
> " filetype detection: Each time a new or existing file is edited,
> " Vim will try to recognize the type of the file and set the 'filetype' option.
> " This will trigger the FileType event, which can be used to set the 
> " syntax highlighting, set options, etc.
> filetype on
> 
> " This actually loads the file "ftplugin.vim" in 'runtimepath'. 
> " (it could be ftplugin/html_example.vim for instance.)
> " The result is that when a file is edited its plugin file is loaded 
> " (if there is one for the detected filetype).
> filetype plugin on
> 
> " This actually loads the file "indent.vim" in 'runtimepath'. 
> " (it could be named indent/html_example.vim for instance.)
> " The result is that when a file is edited its indent file is loaded 
> " (if there is one for the detected filetype). indent-expression
> filetype indent on
> " }}}
> 
> " From plugin restore_view.vim -------------------------------------------- {{{
> " See wiki: http://vim.wikia.com/wiki/Make_views_automatic
> set viewoptions=cursor,folds,slash,unix
> if exists("g:loaded_restore_view")
>     finish
> endif
> let g:loaded_restore_view = 1
> 
> if !exists("g:skipview_files")
>     let g:skipview_files = []
> endif
> 
> function! MakeViewCheck()
>     if &l:diff | return 0 | endif
>     if &buftype != '' | return 0 | endif
>     if expand('%') =~ '\[.*\]' | return 0 | endif
>     if empty(glob(expand('%:p'))) | return 0 | endif
>     if &modifiable == 0 | return 0 | endif
>     if len($TEMP) && expand('%:p:h') == $TEMP | return 0 | endif
>     if len($TMP) && expand('%:p:h') == $TMP | return 0 | endif
> 
>     let file_name = expand('%:p')
>     for ifiles in g:skipview_files
>         if file_name =~ ifiles
>             return 0
>         endif
>     endfor
> 
>     return 1
> endfunction
> 
> augroup AutoView
>     autocmd!
>     " Autosave & Load Views.
>     autocmd BufWritePre,BufWinLeave ?* if MakeViewCheck() | silent! mkview | endif
>     autocmd BufWinEnter ?* if MakeViewCheck() | silent! loadview | endif
> augroup END
> " }}}
> 
> " Vimscript filetype settings (e.g. fold methods)-------------------------- {{{
> " key strokes "za" let you toggle between folding and not folding
> " check the filetype of a file with echo &filetype
> " (for already existing files you need to run the command manually
> " :setlocal foldmethod=marker)
> " more about it: http://vim.wikia.com/wiki/Folding
> "------------------------------------------------------------------------------
> " Enable folding/unfolding with the spacebar
> nnoremap <space> za
> augroup filetype_vim
>   autocmd!		
>   autocmd BufReadPre * setlocal foldmethod=indent
>   autocmd FileType vim setlocal foldmethod=marker foldlevel=0
>   au BufWinEnter * if &fdm == 'indent' | setlocal foldmethod=manual | endif
> augroup END
> "------------------------------------------------------------------------------
> " }}}
> 
> " Python filetype settings (e.g. fold methods)----------------------------- {{{
> "------------------------------------------------------------------------------
> augroup filetype_python
>   autocmd!
>   autocmd FileType python set omnifunc=pythoncomplete#Complete
>   autocmd FileType python setlocal expandtab shiftwidth=4 tabstop=4 
>         \ smartindent 
>         \ cinwords=if,elif,else,for,while,try,except,finally,def,class,with
>   autocmd BufRead *.py set efm=%C\ %.%#,%A\ \
>         \ File\ \"%f\"\\,\ line\ %l%.%#,%Z%[%^\ ]%\\@=%m
>   autocmd FileType python set foldmethod=indent foldlevel=99
>   autocmd BufNewFile,BufRead *.py set tabstop=4 softtabstop=4 
>         \ shiftwidth=4 textwidth=79 expandtab autoindent fileformat=unix
> augroup END
> "------------------------------------------------------------------------------
> " }}}
> 
> " Java filetype settings (e.g. fold methods)------------------------------- {{{
> "------------------------------------------------------------------------------
> augroup filetype_java
>   autocmd!    
>   autocmd FileType java set foldmethod=indent foldlevel=99
> augroup END
> "------------------------------------------------------------------------------
> " }}}
> 
> " Bash filetype settings (e.g. fold methods)------------------------------- {{{
> " manual folds: select in visual mode and press zf, delete it with zd
> "------------------------------------------------------------------------------
> augroup fietype_bash
>   autocmd!    
>   autocmd BufReadPre * setlocal foldmethod=indent
>   autocmd FileType sh set foldmethod=indent foldlevel=99
>   autocmd BufWinEnter * if &fdm == 'indent' | setlocal foldmethod=manual | endif
> augroup END
> "------------------------------------------------------------------------------
> " }}}
> 
> " Options "set options" --------------------------------------------------- {{{
> "------------------------------------------------------------------------------
> "set background=dark              " dark background
> "set backspace=indent,eol,start   " allow backspace in insert mode
> set backspace=2
> "set backup                       " keep a backup file
> "set colorcolumn=+1               " color (textwidth + 1) th column
> set confirm                       " asks whether to save buffer and 
>                                   "abandon buffer or hide it unsaved
> set cursorline                    " highlight current line
> set encoding=utf-8                " set UTF-8 encoding
> "set ff=unix                      " default file types: UNIX
> "set foldmethod=manual            " manual folding
> "set formatoptions+=n             " recognize lists when formatting text
> "set grepprg=grep\ -nH\ $*        " always display filename when grepping
> "set hidden                       " buffers can exists in bg 
>                                   "w/o being in a window
> "set history=40                   " more command history
> set hlsearch                      " highlight current search
> "set ignorecase                   " ignore case for '/regex' search
> "set incsearch                    " incremental search with '/regex' search
> "set linebreak                    " don't wrap text in the middle of a word
> "set lazyredraw                   " turn on lazy redraw (performance++)
> "set listchars=tab:▸\ ,trail:·    " display unprintable chars 		  
> set listchars=tab:▸\ ,trail:·,eol:¶
> "set listchars=eol:¬,tab:>·,trail:~,extends:>,precedes:<,space:␣
> "set nolist                        "␣display␣unprintable␣chars␣(see␣listchars)¬
> "set magic                        " set magic for regex
> "set matchtime=3                  " show matching parent .3sec (default: .5)
> "set modelines=0                  " no modelines
> "set noautoread                   " don't re-read a file changed outside of Vim
> set nocompatible                  " no compatible with VI
> "set nofoldenable                 " don't fold by default
> "set nojoinspaces                 " use only one space after a dot
> "set nospell                      " do not use spell checking
> "set nonumber                     " to display line numbers (Toggle F6)
> "set nowrap                       " does not wrap long lines
> "set numberwidth=1                " use only 1 column (+1 space) while possible
> "set pumheight=10                 " size of completion window: 10 lines
> set ruler                         " show the cursor position all the time
> set scrolloff=5                   " keep 5 context lines above/below the cursor
> set shell=/bin/bash               " set Bash shell
> "set showcmd                      " show current incomplete command
> set showmatch                     " show matching braces/brackets/etc
> set splitright                     " vsplit opens new window to the right
> "set t_Co=256                     " the terminal has 256 colors
> "set textwidth=79                  " text default width = 79 columns
> set viminfo='1000,n$HOME/.vim/files/info/viminfo " plug.vim asked for this line
>                                   "and startify does complain if it is not here
> "set wrapmargin=0                  "turn on/off automatic wrapping while writing
> set whichwrap+=<,>,h,l,[,]        " allow left and right arrow to go to next 
>                                   " wrapped line  in normal and visual mode
> " -----------------------------------------------------------------------------
> " }}}
> 
> " highlighting syntax and cursorline -------------------------------------- {{{
> " -----------------------------------------------------------------------------
> " syntax highlighting
> syntax sync minlines=256
> syntax sync maxlines=1024
> syntax on
> 
> " hi (highlight) cursorline
> hi CursorLine cterm=NONE ctermbg=black ctermfg=NONE
> " -----------------------------------------------------------------------------
> " }}}
> 
> " Indetation and Tab to Space --------------------------------------------- {{{
> " -----------------------------------------------------------------------------
> "set autoindent       " auto-indentation
> set expandtab         " replace tabs with spaces, tab becomes shotcut for 
>                       "inserting x spaces
> "set smartindent      " no autoindent when starting a new line
> "set shiftround       " > & < cmds round the indent to a multpl of sw
> set shiftwidth=2      " use 2-spaces indentation
> set softtabstop=2     " 1 tab = x spaces when editing a file
> set tabstop=2         " 1 tab = x spaces when file is opened
> " -----------------------------------------------------------------------------
> " }}} 
> 
> " Wildmenu settings-------------------------------------------------------- {{{
> " wildmenu shows menu of possible files and folders in command line
> " -----------------------------------------------------------------------------
> set wildmenu                    " show completion possibilities in command mode
> set wildignore+=.hg,.git,.svn   " version control
> set wildignore+=*.jpg,*.png     " images
> set wildignore+=*.gif
> set wildignore+=*~,*.sw?        " temporary/swap files
> set wildignore+=.DS_Store
> set wildignore+=*.o,*.cmo,*.cmx " compiled object files / bytecode
> set wildignore+=*.pyc
> set wildignore+=*.mo            " other compiled files
> set wildignore+=*.odt,*.pdf     " other binary files
> set wildignore+=venv,htmlcov    " directories
> set wildignore+=__pycache__
> set wildignore+=*.jar,*.zip     " archives / compressed files
> set wildignore+=*.gz,*.tar
> set wildignore+=*.db
> " -----------------------------------------------------------------------------
> " }}}
> 
> " Plugin "javacomplete" settings------------------------------------------- {{{
> " 2018: downloaded javacomplete0.77.1.2.zip
> " placed into ~/.vim/autoload: javacomplete.vim, 
> "                               java_parser.vim, Reflection.java
> " placed into ~/.vim/: /doc with 2 files: javacomplete.txt, tags
> " Had to compile ~/.vim/autoload/Reflection.java --> Reflection.class
> "------------------------------------------------------------------------------
> " Set 'omnifunc' option. e.g.
> " setlocal omnifunc=javacomplete#Complete
> " augroup (auotcmd!) prevents adding duplicate 
> " autocomands everytime .vimrc is sourced
> augroup plugin_javacomplete
> 	    autocmd!
> 			autocmd FileType java setlocal omnifunc=javacomplete#Complete
> augroup END
> 
> " Set 'completefunc' option to show parameters information IF YOU LIKE. e.g.
> setlocal completefunc=javacomplete#CompleteParamsInfo
> " You can map as follows for better display: (Did not work: use <C-X><C-O>)
> inoremap <buffer> <C-X><C-U> <C-X><C-U><C-P>
> inoremap <buffer> <C-S-Space> <C-X><C-U><C-P>
> "------------------------------------------------------------------------------
> " }}}
> 
> " In Tmux Pane and Vim Status Line -> set document title------------------- {{{
> " augroup (auotcmd!) prevents adding duplicate 
> " autocomands everytime .vimrc is sourced
> " -----------------------------------------------------------------------------
> " tmux window and pane line (sets document title)
> augroup tmux_window_and_paneline
>       autocmd!
>       autocmd BufEnter * call system("tmux select-pane -T" . expand('%:t') )
>       autocmd VimLeave * call system("tmux select-pane -T 'bash' ")
> augroup END
> 
> " status line in vim (sets document title)
> augroup vim_statusline
>       autocmd!
>       autocmd BufEnter * let &titlestring = ' ' . expand("%:t")
>       set title
> augroup END
> " -----------------------------------------------------------------------------
> " }}}
> 
> " Plugin "python-mode" ---------------------------------------------------- {{{
> "------------------------------------------------------------------------------
> "installation tip
> let g:pymode_python = 'python3'
> 
> " copied that one from  https://github.com/tony/vim-config-framework/
> " tree/01def0b72494febbb6d7a05d9990c8a92a088593/
> " and adapted and added stuff from :help pymode 
> function! StartPymode()
>   let g:pymode_virtualenv = 1 " Auto fix vim python paths if virtualenv enabled
>   let g:pymode_folding= 1  " Enable python folding
>   let g:pymode_syntax = 1
>   let g:pymode_syntax_all = 1
>   let g:pymode_breakpoint = 1
>   let g:pymode_breakpoint_bind = '<leader>b'
>   let g:pymode_run = 1
>   let g:pymode_run_bind = '<leader>r'
> 
>   let g:pymode_rope = 1
>   if g:pymode_rope != 0
>     let g:pymode_rope_goto_definition_bind = '<C-c>g'
>     let g:pymode_rope_completion = 1
>     let g:pymode_rope_complete_on_dot = 1
>     let g:pymode_rope_completion_bind = '<C-Space>'
>     let g:pymode_rope_autoimport = 1
>     let g:pymode_rope_autoimport_bind = '<C-c>ra'
>     let g:pymode_rope_module_to_package_bind = '<C-c>r1p'
>     let g:pymode_rope_extract_method_bind = '<C-c>rm'
>     let g:pymode_rope_extract_variable_bind = '<C-c>rl'
>   endif
> 
>   let g:pymode_lint = 1
>   if g:pymode_lint != 0
>     if exists('flake8')
>       let g:pymode_lint_checkers = []
>       autocmd BufWritePost *.py call Flake8()
>     else
>       let g:pymode_lint_checkers = ['pep8', 'pep257', 'pyflakes', 'mccabe']
>     endif
>     let g:pymode_lint_ignore = 'C0111,D100,D101,D102,D103'
>     let g:pymode_lint_sort = ['E', 'C', 'W', 'R', 'I', 'F', 'D']
>     let g:pymode_lint_unmodified = 1
>   endif
> endfunction
> 
> call StartPymode()
> "------------------------------------------------------------------------------
> " }}}
> 
> " Wimman Manpage Viewer --------------------------------------------------- {{{
> " Access Linux Man pages directly in Vim
> " Shift-k with cursor over keyword, :Man searchpattern
> " -----------------------------------------------------------------------------
> let $GROFF_NO_SGR=1
> runtime ftplugin/man.vim
> " -----------------------------------------------------------------------------
> " }}}
> 
> " Markdown Preview in Browser with Grip ----------------------------------- {{{
> " sudo apt install grip
> " -----------------------------------------------------------------------------
> noremap <silent> <leader>md :call Open_Md_Files_With_Grip_In_Firefox()<cr>
> function! Open_Md_Files_With_Grip_In_Firefox() abort
>   " run grip in terminal with current buffer (%) whole path(:p) 
>   " in background (&) 
>   " no messages (> /dev/null 2>&1)
>   execute ':!grip ' . shellescape(expand('%:p')).'> /dev/null 2>&1 &'
>   " start firefox tab with grip server port
>   execute ':!firefox http://localhost:6419'
> endfunction 
> "------------------------------------------------------------------------------
> " }}}
> 
> " Autosave and autoreload all buffers ------------------------------------- {{{ 
> " copied from here:
> " https://stackoverflow.com/questions/2490227/
> " how-does-vims-autoread-work/20418591#20418591
> " Autocmd tutorial:
> " https://www.ibm.com/developerworks/library/l-vim-script-5/index.html
> " autocmd  EventName  filename_pattern   :command
> "------------------------------------------------------------------------------
> "
> " Save whenever switching windows or leaving vim. This is useful when running
> " the tests inside vim without having to save all files first.
> au FocusLost,WinLeave * :silent! wa
> 
> " Trigger autoread when changing buffers or coming back to vim.
> " (Instead of shelling out ! with an empty command
> " :checktime command could be used)
> au FocusGained,BufEnter * :silent! !
> 
> " When switching panes in tmux, an escape sequence is printed. Redrawing gets
> " rid of it. See https://gist.github.com/mislav/5189704#comment-951447
> au FocusLost * :redraw!
> " }}}
> ```
>
> 📎
> </details>


### 🌎 Links
> Please click the button below, if you would like to navigate to another page of
this repository.
> <details>
> <summary> 📖 click me to see the links </summary>
> 🌎 
>
> [.vimrc Code: Scripts to download][1501]  
> [.vimrc Wiki: Home][1502]  
>
> 🌎 
> </details>


### 💻 About me
> My name is Roland Benz, I live in Zurich, Switzerland and decided spontaneously to dedicate my time and knowledge to some projects on GitHub. By clicking the button below you will get all the necessary information with respect to hiring and donations.
>
> <details>
> <summary> 📖 please click me ... </summary>
>
> :dizzy:
>
> ##### Hiring and Collaboration
> There is a [personal repository][602] dedicated to hiring and collaboration. If you are located in Switzerland this is the place, where you can find some sort of CV and contact information.
>
> ##### Donations 
> The qoolixiloop repositories will constantly be filled with great content. This service to the general public comes as a huge effort from my side. In case you are a wealthy person or an executive of a big organization, not knowing, where to invest all the money that is pouring in, there is hope on the horizon. Below you will find my lonely and empty bank account, grateful and happy about any kind of attention. 
>
> :dizzy:
>
> <details>
> <summary> 📖 show details for a bank transfer </summary>
>
> :dizzy:
>
> Details for a bank transfer to my account   
> Informations pour un virement bancaire sur mon compte   
> Detalles para una transferencia bancaria a mi cuenta   
> Angaben für eine Überweisungen auf mein Konto   
>
> | :dizzy:                  | Details / Information / Detalles / Angaben  
> | :--------------------------- | :--------------------------------------- |   
> BIC (SWIFT-Code) of my bank | POFICHBEXXX   
> BIC (SWIFT-Code) de ma banque | POFICHBEXXX   
> BIC (SWIFT-Code) de mi banco | POFICHBEXXX 
> BIC (SWIFT-Code) meiner Bank |	POFICHBEXXX   
> :dizzy: | :dizzy: |
> Name/Adresse of my bank |  PostFinance AG, Mingerstrasse 20, 3030 Bern, Switzerland   
> Nom et adresse de ma banque | PostFinance AG, Mingerstrasse 20, 3030 Bern, Suisse   
> Nombre y dirección de mi banco | PostFinance AG, Mingerstrasse 20, 3030 Bern, Suiza  
> Name/Adresse meiner Bank |  PostFinance AG, Mingerstrasse 20, 3030 Bern, Schweiz   
> :dizzy: | :dizzy: |
> My account number (IBAN)   |  CH08 0900 0000 8007 4635 1   
> Mon numéro de compte |  CH08 0900 0000 8007 4635 1   
> Mi número de cuenta |  CH08 9000 0000 8007 4635 1   
> Meine Kontonummer (IBAN)   |  CH08 0900 0000 8007 4635 1   
> :dizzy: | :dizzy: |
> My name and address | Roland Benz, Felsber 2, 8052 Zurich, Switzerland   
> Mon nom et adresse  | Roland Benz, Felsber 2, 8052 Zurich, Suisse   
> Mi nombre y dirección | Roland Benz, Felsberg 2, 8052 Zurich, Suiza   
> Mein Name und Adresse  | Roland Benz, Felsberg 2, 8052 Zürich, Schweiz	 
>
> :dizzy:
> </details>
>
> </details>

<p align="center">
<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=ZJSNJNBGL8MVE&source=url" target="_blank">
  <img src="https://www.paypalobjects.com/en_US/CH/i/btn/btn_donateCC_LG.gif"/>
</a>  
</p>

------------------------
qoolixiloop, 9. Dec. 2018  




[//]: # (links only needed for 'qool-tmux-loop.wiki')

[1]: pictures/vimrc_1.png
[2]: pictures/vimrc_2.png
[3]: pictures/vimrc_3.png
[4]: pictures/vimrc_4.png
[5]: pictures/vimrc_5.png
[6]: pictures/vimrc_6.png
[71]: pictures/vimrc_7a.png
[72]: pictures/vimrc_7b.png
[8]: pictures/vimrc_8.png
[9]: pictures/vimrc_9.png
[10]: pictures/vimrc_10.png
[11]: pictures/vimrc_11.png
[12]: pictures/vimrc_12.png
[13]: pictures/vimrc_13.png
[14]: pictures/vimrc_14.png
[15]: pictures/vimrc_15.png
[16]: pictures/vimrc_16.png
[17]: pictures/vimrc_17.png
[18]: pictures/vimrc_18.png
[19]: pictures/vimrc_19.png
[20]: pictures/vimrc_20.png
[21]: pictures/vimrc_21.png
[22]: pictures/vimrc_22.png
[23]: pictures/vimrc_23.png
[24]: pictures/vimrc_24.png
[25]: pictures/vimrc_25.png
[26]: pictures/vimrc_26.png
[27]: pictures/vimrc_27.png
[28]: pictures/vimrc_28.png
[29]: pictures/vimrc_29.png
[30]: pictures/vimrc_30.png


[//]: # (github.com links of 'Code: README.md' and 'Wiki: Home.md')

[101]: https://github.com/qoolixiloop/qool-helloworld-loop "qool-helloworld-loop"
[102]: https://github.com/qoolixiloop/qool-helloworld-loop/wiki "qool-helloworld-loop.wiki"
[201]: https://github.com/qoolixiloop/qool-angular2-loop "qool-angular2-loop"
[202]: https://github.com/qoolixiloop/qool-angular2-loop/wiki "qool-angular2-loop.wiki"
[301]: https://github.com/qoolixiloop/qool-awk-loop "qool-awk-loop"
[302]: https://github.com/qoolixiloop/qool-awk-loop/wiki "wikiqool-awk-loop.wiki"
[401]: https://github.com/qoolixiloop/qool-bash-loop "qool-bash-loop"
[402]: https://github.com/qoolixiloop/qool-bash-loop/wiki "wikiqool-bash-loop.wiki"
[501]: https://github.com/qoolixiloop/qool-c-loop "qool-c-loop"
[502]: https://github.com/qoolixiloop/qool-c-loop/wiki "qool-c-loop/wiki"
[601]: https://github.com/qoolixiloop/qool-cv-loop "qool-cv-loop"
[602]: https://github.com/qoolixiloop/qool-cv-loop/wiki "qool-cv-loop/wiki"
[701]: https://github.com/qoolixiloop/qool-git-loop "qool-git-loop"
[702]: https://github.com/qoolixiloop/qool-git-loop/wiki "qool-git-loop/wiki"
[801]: https://github.com/qoolixiloop/qool-java-loop "qool-java-loop"
[802]: https://github.com/qoolixiloop/qool-java-loop/wiki "qool-java-loop/wiki"
[901]: https://github.com/qoolixiloop/qool-linux-loop "qool-linux-loop"
[902]: https://github.com/qoolixiloop/qool-linux-loop/wiki "qool-linux-loop/wiki"
[1001]: https://github.com/qoolixiloop/qool-markdown-loop "qool-markdown-loop"
[1002]: https://github.com/qoolixiloop/qool-markdown-loop/wiki "qool-markdown-loop/wiki"
[1101]: https://github.com/qoolixiloop/qool-python-loop "qool-python-loop"
[1102]: https://github.com/qoolixiloop/qool-python-loop/wiki "qool-python-loop/wiki"
[1201]: https://github.com/qoolixiloop/qool-springboot-loop "qool-springboot-loop"
[1202]: https://github.com/qoolixiloop/qool-springboot-loop/wiki "qool-springboot-loop/wiki"
[1301]: https://github.com/qoolixiloop/qool-tmux-loop "qool-tmux-loop"
[1302]: https://github.com/qoolixiloop/qool-tmux-loop/wiki "qool-tmux-loop/wiki"
[1401]: https://github.com/qoolixiloop/qool-vim-loop "qool-vim-loop"
[1402]: https://github.com/qoolixiloop/qool-vim-loop/wiki "qool-vim-loop/wiki"
[1501]: https://github.com/qoolixiloop/qool-.vimrc-loop "qool-.vimrc-loop"
[1502]: https://github.com/qoolixiloop/qool-.vimrc-loop/wiki "qool-.vimrc-loop/wiki"


[//]: # (github.com links of all other 'Wiki: pages.md')

[303]: https://github.com/qoolixiloop/qool-awk-loop/wiki/awk-cheet-sheet
[304]: https://github.com/qoolixiloop/qool-awk-loop/wiki/bash-script-with-awk-to-learn-from-example
[403]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-script-to-learn-from-example
[404]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-script-template
[405]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-scripting-cheetsheet
[406]: https://github.com/qoolixiloop/qool-bash-loop/wiki/bash-scripting-reference-cards
[703]: https://github.com/qoolixiloop/qool-git-loop/wiki/a-.gitignore-template
[704]: https://github.com/qoolixiloop/qool-git-loop/wiki/commands-and-graphical-representation
[903]: https://github.com/qoolixiloop/qool-linux-loop/wiki/sed-in-a-nutshell
[904]: https://github.com/qoolixiloop/qool-linux-loop/wiki/bash-script-with-sed-to-learn-from-example
[905]: https://github.com/qoolixiloop/qool-linux-loop/wiki/grep-in-a-nutshell
[906]: https://github.com/qoolixiloop/qool-linux-loop/wiki/bash-script-with-grep-to-learn-from-example
[907]: https://github.com/qoolixiloop/qool-linux-loop/wiki/cut-in-a-nutshell
[1003]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/browser-navigation-with-grip-running
[1004]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/add-paypal-button
[1005]: https://github.com/qoolixiloop/qool-markdown-loop/wiki/add-images
[1303]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/pair-programming-with-tmate
[1304]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/tmux-cheet-sheet
[1305]: https://github.com/qoolixiloop/qool-tmux-loop/wiki/tmux-start-up-script
[1503]: https://github.com/qoolixiloop/qool-.vimrc-loop/wiki/My-.vimrc-configruation-file-explained-in-detail


