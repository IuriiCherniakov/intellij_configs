# intellij_configs
```
" .ideavimrc is a configuration file for IdeaVim plugin. It uses
"   the same commands as the original .vimrc configuration.
" You can find a list of commands here: https://jb.gg/h38q75
" Find more examples here: https://jb.gg/share-ideavimrc

" Highlight copied texti
Plug 'machakann/vim-highlightedyank'
" Commentary plugin
Plug 'tpope/vim-commentary'

source ~/.vimrc
"" -- Suggested options --
" Show a few lines of context around the cursor. Note that this makes the
" text scroll if you mouse-click near the start or end of the window.
set scrolloff=5
set notimeout
set surround
" Needs to be installed
set which-key

let mapleader = ","

imap jk <Esc>

" <leader><leader> to activate
set easymotion
"Search for chars in single line
nmap s <Plug>(easymotion-sl)

nmap <leader>ne :NERDTree<cr>
" See file in tree view
nmap <leader>nf <Action>(SelectInProjectView)
" Hide tab
nmap <leader>nh <Action>(HideActiveWindow)

nmap <leader>t <Action>(ActivateTerminalToolWindow)

nmap <leader>f <Action>(ReformatWithPrettierAction)

" Stop bad habits with arrow keys
"nnoremap <up> <nop>
"nnoremap <down> <nop>
"nnoremap <left> <nop>
"nnoremap <right> <nop>
" inoremap <up> <nop>
" inoremap <down> <nop>
" inoremap <left> <op>
" inoremap <right> <nop>
nnoremap j gj
nnoremap k gk

" Screen adjustments
nmap <leader>vz <Action>(ToggleZenMode)
nmap <leader>vf <Action>(ToggleFullScreen)
nmap <leader>vp <Action>(TogglePresentationMode)

" IDE implementation flows, glance view, implementation, then interface
nmap <leader>u <Action>(ShowHoverInfo)
nmap <leader>y <Action>(QuickImplementations)
nmap <leader>b <Action>(GotoImplementation)
nmap <leader>g <Action>(GotoSuperMethod)
nmap <leader>us <Action>(ShowUsages)

" Menu helpers
nmap <leader>i <Action>(RefactoringMenu)
map <leader>o <Action>(ShowErrorDescription)

map <leader>cp <Action>(Git.Commit.And.Push.Executor)<cr>


" Do incremental searching.
set incsearch

" Don't use Ex mode, use Q for formatting.
map Q gq
" --- Enable IdeaVim plugins https://jb.gg/ideavim-plugins


"" -- Map IDE actions to IdeaVim -- https://jb.gg/abva4t
"" Map \r to the Reformat Code action
"map \r <Action>(ReformatCode)

"" Map <leader>d to start debug
"map <leader>d <Action>(Debug)

"" Map \b to toggle the breakpoint on the current line
"map \b <Action>(ToggleLineBreakpoint)
" Pulls up prompt to use a generator
vmap <leader>ai <Action>(AIAssistant.Editor.AskAiAssistantInEditor)
nmap <leader>ai <Action>(AIAssistant.Editor.AskAiAssistantInEditor)

" Relies on TabShifter plugin to be installed, Changes focus of cursor
nmap <C-h> <Action>(TabShiftActions.MoveFocusLeft)
nmap <C-j> <Action>(TabShiftActions.MoveFocusDown)
nmap <C-k> <Action>(TabShiftActions.MoveFocusUp)
nmap <C-l> <Action>(TabShiftActions.MoveFocusRight)

" Relies on TabShifter and splits screens in the direction
nmap <leader>h <Action>(TabShiftActions.ShiftLeft)
nmap <leader>j <Action>(TabShiftActions.ShiftDown)
nmap <leader>k <Action>(TabShiftActions.ShiftUp)
nmap <leader>l <Action>(TabShiftActions.ShiftRight)

" AI short cuts
nmap <leader>co <Action>(Vcs.LLMCommitMessageAction)

" Remap multiple-cursors shortcuts to match terryma/vim-multiple-cursors
nmap <C-n> <Plug>NextWholeOccurrence
xmap <C-n> <Plug>NextWholeOccurrence
nmap g<C-n> <Plug>NextOccurrence
xmap g<C-n> <Plug>NextOccurrence
xmap <C-x> <Plug>SkipOccurrence
xmap <C-p> <Plug>RemoveOccurrence

" Note that the default <A-n> and g<A-n> shortcuts don't work on Mac due to dead keys.
" <A-n> is used to enter accented text e.g. ñ
" Feel free to pick your own mappings that are not affected. I like to use <leader>
nmap <leader><C-n> <Plug>AllWholeOccurrences
xmap <leader><C-n> <Plug>AllWholeOccurrences
nmap <leader>g<C-n> <Plug>AllOccurrences
xmap <leader>g<C-n> <Plug>AllOccurrences
```
