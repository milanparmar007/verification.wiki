# ctags
--langdef=systemverilog 
--langmap=systemverilog:.sv.svh.svi.v 
--regex-systemverilog=/^\s*(\b(static|local|virtual|protected)\b)*\s*\bclass\b\s*(\b\w+\b)/\3/c,class/ 
--regex-systemverilog=/^\s*(\b(static|local|virtual|protected)\b)*\s*\btask\b\s*(\b(static|automatic)\b)?\s*(\w+::)?\s*(\b\w+\b)/\6/t,task/ 
--regex-systemverilog=/^\s*(\b(static|local|virtual|protected)\b)*\s*\bfunction\b\s*(\b(static|automatic)\b)?\s*\b\w+\b(\s*\[.+\])*\s*(\w+::)?\s*(\b\w+\b)/\7/f,function/ 

--regex-systemverilog=/^\s*\bmodule\b\s*(\b\w+\b)/\1/m,module/ 
--regex-systemverilog=/^\s*\bprogram\b\s*(\b\w+\b)/\1/p,program/ 
--regex-systemverilog=/^\s*\binterface\b\s*(\b\w+\b)/\1/i,interface/ 
--regex-systemverilog=/^\s*\btypedef\b\s+.*\s+(\b\w+\b)\s*;/\1/e,typedef/ 
--regex-systemverilog=/^\s*`define\b\s*(\b\w+\b)/\1/d,define/ 
--regex-systemverilog=/}\s*(\b\w+\b)\s*;/\1/e,typedef/ 

--regex-systemverilog=/^\s*(\b(static|local|private|rand)\b)*\s*(\b(shortint|int|longint)\b)\s*(\bunsigned\b)?(\s*\[.+\])*\s*(\b\w+\b)/\7/v,variable/ 
--regex-systemverilog=/^\s*(\b(static|local|private|rand)\b)*\s*(\b(byte|bit|logic|reg|integer|time)\b)(\s*\[.+\])*\s*(\b\w+\b)/\6/v,variable/ 
--regex-systemverilog=/^\s*(\b(static|local|private)\b)*\s*(\b(real|shortreal|chandle|string|event)\b)(\s*\[.+\])*\s*(\b\w+\b)/\6/v,variable/ 
--regex-systemverilog=/(\b(input|output|inout)\b)?\s*(\b(wire|reg|logic)\b)\s*(\[.+\])?\s*(\b\w+\b)/\6/v,variable/ 
--regex-systemverilog=/(\b(parameter|localparam)\b).+(\b\w+\b)\s*=/\3/a,parameter/

--regex-systemverilog=/^[ \b]*(static)?[ \b]*(local)?[ \b]*(private)?[ \b]*(rand)?[ \b]*logic[ \b]*([a-zA-Z_0-9]+).*/`\5/v,variable/
--regex-systemverilog=/^[ \b]*(static)?[ \b]*(local)?[ \b]*(private)?[ \b]*(rand)?[ \b]*reg[ \b]*([a-zA-Z_0-9]+).*/`\5/v,variable/
--regex-systemverilog=/^[ \b]*(static)?[ \b]*(local)?[ \b]*(private)?[ \b]*(rand)?[ \b]*integer[ \b]*([a-zA-Z_0-9]+).*/`\5/v,variable/
--regex-systemverilog=/^[ \b]*(static)?[ \b]*(local)?[ \b]*(private)?[ \b]*(rand)?[ \b]*time[ \b]*([a-zA-Z_0-9]+).*/`\5/v,variable/

--regex-systemverilog=/^[ \b]*(static)?[ \b]*(local)?[ \b]*(private)?[ \b]*real[ \b]*([a-zA-Z_0-9]+).*/`\4/v,variable
--regex-systemverilog=/^[ \b]*(static)?[ \b]*(local)?[ \b]*(private)?[ \b]*shortreal[ \b]*([a-zA-Z_0-9]+).*/`\4/v,variable/

--regex-systemverilog=/^[ \b]*(static)?[ \b]*(local)?[ \b]*(private)?[ \b]*chandle[ \b]*([a-zA-Z_0-9]+).*/`\4/v,variable/
--regex-systemverilog=/^[ \b]*(static)?[ \b]*(local)?[ \b]*(private)?[ \b]*string[ \b]*([a-zA-Z_0-9]+).*/`\4/v,variable/

--regex-systemverilog=/^[ \b]*(static)?[ \b]*(local)?[ \b]*(private)?[ \b]*event[ \b]*([a-zA-Z_0-9]+).*/`\4/v,variable/

--regex-systemverilog=/^[ \b]*`SVT_REPLACEABLE_DEFINE\([ \b]*([a-zA-Z_0-9]+),.*\)/`\1/d,define/

--regex-systemverilog=/^\s*signal\b\s*:/\1/s,signal/
--regex-systemverilog=/^\s*:(in|out)/\1/s,signal/
--systemverilog-kinds=+ctfmpied

--langdef=altsystemverilog
--regex-altsystemverilog=/^[ \b]*(extern)?[ \b]*(virtual)?[ \b]*(protected)?[ \b]*class[ \b]*([a-zA-Z_0-9]+)/\4/c,class/
--regex-altsystemverilog=/^[ \b]*(extern)?[ \b]*(virtual)?[ \b]*(protected)?[ \b]*task[ \b]*.*[ \b]+([a-zA-Z_0-9]+)[\b]*[(;]/\4/t,task
--regex-altsystemverilog=/^[ \b]*(extern)?[ \b]*(virtual)?[ \b]*(protected)?[ \b]*function[ \b]*.*[ \b]+([a-zA-Z_0-9]+)[ \b]*[(;]/\4/f,function/
--regex-altsystemverilog=/^[ \b]*(virtual)?[ \b]*task[ \b]*.*[ \b]+([a-zA-Z_0-9]+)[\b]*[(;]/\2/t,task/
--regex-systemverilog=/.*(\b([A-Z_0-9]+)\b).*/\1/n,enum/

--langmap=vhdl:.vhd
--regex-vhdl=/^[ \t]*package[ \t]+([^ ]+) is/\1/d,package declarations/i
--regex-vhdl=/^[ \t]*package[ \t]+body[ \t]+([^ ]+) is/\1/b,package bodies/i
--regex-vhdl=/^[ \t]*architecture[ \t]+([^ ]+) of/\1/a,architecture specifications/i
--regex-vhdl=/^[ \t]*entity[ \t]+([^ ]+) is/\1/e,entities/i
--regex-vhdl=/^[ \t]*([^ \t:]+)[ \t]*:[ \t]*process[ \t]*\(/\1/p,processes/i
--regex-vhdl=/^[ \t]*function[ \t]+([a-z0-9_]+)/\1/f,functions/i
--regex-vhdl=/^[ \t]*procedure[ \t]+([a-z0-9_]+)/\1/r,procedures/i
--regex-vhdl=/^[ \t]*type[ \t]+([^ ]+) is/\1/t,type declarations/i
--regex-vhdl=/^[ \t]*([^ ]+)[ \t]*:[ \t]*(in|out)/\1/s,port/i
--regex-vhdl=/^[ \t]*signal[ \t]+([^ ]+) :/\1/c,signal/i
--regex-vhdl=/^[ \t]*signal[ \t]*([^ ]+)/\1/s,signals/i
--regex-vhdl=/^[ \t]*variable[ \t]*([^ ]+)/\1/v,variable/i

--langdef=unused
--regex-vhdl=/^[ \t]*function[ \t]+([a-z0-9_]+) *(\([^\)]\))?[ \t]*return [^ \t]+[ \t]*;/\1/x,function declarations/i
--regex-vhdl=/^[ \t]*function[ \t]+([a-z0-9_]+) *(\([^\)]\))?[ \t]*return [^ \t]+[ \t]+is/\1/y,function bodies/i
--regex-vhdl=/^[ \t]*procedure[ \t]+([a-z0-9_]+) *(\([^\)]\))?[ \t]*;/\1/x,procedure declarations/i
--regex-vhdl=/^[ \t]*procedure[ \t]+([a-z0-9_]+) *(\([^\)]\))?[ \t]+is/\1/y,procedure bodies/i

---------------------------------------------------------------------
--->                   #   vimrc file                              <---
"colorscheme desert256
"colorscheme slate
"colorscheme night
"colorscheme dusk
"colorscheme desertEx
colorscheme duoduo
"colorscheme leo
"colorscheme dante
"colorscheme candycode
"colorscheme jellybeans
"colorscheme fruity

"set bg=dark
set nocompatible
filetype plugin on
runtime /home/milanp/.vim/bundle/matchit.zip/plugin/matchit.vim
  ""let b:match_words=
  ""  \ '\<begin\>:\<end\>,' .
  ""  \ '\<case\>\|\<casex\>\|\<casez\>:\<endcase\>,' .
  ""  \ '\<module\>:\<endmodule\>,' .
  ""  \ '\<if\>:\<else\>,' .
  ""  \ '\<function\>:\<endfunction\>,' .
  ""  \ '`ifdef\>:`else\>:`endif\>,' .
  ""  \ '\<task\>:\<endtask\>,' .
  ""  \ '\<class\>:\<endclass\>,' .
  ""  \ '\<foo\>:\<bar\>,' .
  ""  \ '\<specify\>:\<endspecify\>'
"let b:match_words = '\<if\>:\<endif\>,'
"		\ . '\<while\>:\<continue\>:\<break\>:\<endwhile\>'
"
if filereadable(expand("~/.vimrc.bundles"))
  source ~/.vimrc.bundles
endif    
"if exists("loaded_matchit")
"  let b:match_ignorecase=0
"  let b:match_words=
"    \ '\<begin\>:\<end\>,' .
"    \ '\<case\>\|\<casex\>\|\<casez\>:\<endcase\>,' .
"    \ '\<module\>:\<endmodule\>,' .
"    \ '\<if\>:\<else\>,' .
"    \ '\<function\>:\<endfunction\>,' .
"    \ '`ifdef\>:`else\>:`endif\>,' .
"    \ '\<task\>:\<endtask\>,' .
"    \ '\<class\>:\<endclass\>,' .
"    \ '\<foo\>:\<bar\>,' .
"    \ '\<specify\>:\<endspecify\>'
"endif


"##########################################################"
set guifont=Monospace\ 12
set nu
map <F2> :w!<ENTER>
map <C-c> <ESC>:tabnew %<ENTER><ESC>:E<ENTER>
"map <C-x> <ESC>:tabnew <ENTER>
map <F7> <ESC>:source ~/.vimrc <ENTER>
map <C-s> <ESC> yy<ESC> :tabe ~/scripts/saved_line/ <ENTER> <Insert>

"hi cursorline ctermfg=Green ctermbg=Yellow cterm=bold guifg=black guibg=Yellow gui=bold
"hi cursorcolumn ctermfg=Green ctermbg=Yellow cterm=bold guifg=black guibg=Yellow gui=bold
"hi  cursorline   cterm=NONE ctermbg=green ctermfg=yellow guibg=#000000
"hi  cursorcolumn   cterm=NONE ctermbg=green ctermfg=yellow guibg=#000000
"hi cursor ctermfg=White ctermbg=Green cterm=bold guifg=black guibg=Yellow gui=bold
set cursorline
autocmd InsertEnter * highlight CursorLine guibg=#000050 guifg=fg
autocmd InsertLeave * highlight CursorLine guibg=#004000 guifg=fg
set cursorcolumn
autocmd InsertEnter * highlight CursorColumn ctermfg=White ctermbg=Yellow cterm=bold guifg=white guibg=Green gui=bold
autocmd InsertLeave * highlight CursorColumn ctermfg=Black ctermbg=Yellow cterm=bold guifg=Black guibg=Green gui=NONE
set incsearch
" no swap file
"set backupdir=~/.vim/backup//
"set directory=~/.vim/swap//
"set undodir=~/.vim/undo//
set nobackup
set noswapfile
" intendation
set si
set ai
"set smartindent
set tabstop=4
set shiftwidth=4
set expandtab
" auto save when cursor goes away
:au FocusLost * silent! wa!
  
filetype plugin indent on
filetype on
syntax on
filetype indent on
cabbrev E Explore
command! E Explore
set spelllang=en
set spellfile=~/.vim/spell/en.utf-8.add
set spell
"###########################################################################
" An example for a vimrc file.
"
" Maintainer:	Bram Moolenaar <Bram@vim.org>
" Last change:	2016 Apr 05
"
" To use it, copy it to
"     for Unix and OS/2:  ~/.vimrc
"	      for Amiga:  s:.vimrc
"  for MS-DOS and Win32:  $VIM\_vimrc
"	    for OpenVMS:  sys$login:.vimrc

" When started as "evim", evim.vim will already have done these settings.
if v:progname =~? "evim"
  finish
endif

" Use Vim settings, rather than Vi settings (much better!).
" This must be first, because it changes other options as a side effect.
set nocompatible

" allow backspacing over everything in insert mode
set backspace=indent,eol,start

 set nobackup		" do not keep a backup file, use versions instead
"if has("vms")
"  set nobackup		" do not keep a backup file, use versions instead
"else
"  set backup		" keep a backup file (restore to previous version)
"endif
set history=50		" keep 50 lines of command line history
set ruler		" show the cursor position all the time
set showcmd		" display incomplete commands
set incsearch		" do incremental searching

" For Win32 GUI: remove 't' flag from 'guioptions': no tearoff menu entries
" let &guioptions = substitute(&guioptions, "t", "", "g")

" Don't use Ex mode, use Q for formatting
map Q gq

" CTRL-U in insert mode deletes a lot.  Use CTRL-G u to first break undo,
" so that you can undo CTRL-U after inserting a line break.
inoremap <C-U> <C-G>u<C-U>

" In many terminal emulators the mouse works just fine, thus enable it.
if has('mouse')
  set mouse=a
endif

" Switch syntax highlighting on when the terminal has colors or when using the
" GUI (which always has colors).
if &t_Co > 2 || has("gui_running")
  syntax on

  " Also switch on highlighting the last used search pattern.
  set hlsearch

  " I like highlighting strings inside C comments.
  let c_comment_strings=1
endif

" Only do this part when compiled with support for autocommands.
if has("autocmd")

  " Enable file type detection.
  " Use the default filetype settings, so that mail gets 'tw' set to 72,
  " 'cindent' is on in C files, etc.
  " Also load indent files, to automatically do language-dependent indenting.
  filetype plugin indent on

  " Put these in an autocmd group, so that we can delete them easily.
  augroup vimrcEx
  au!

  " For all text files set 'textwidth' to 78 characters.
  autocmd FileType text setlocal textwidth=78

  " When editing a file, always jump to the last known cursor position.
  " Don't do it when the position is invalid or when inside an event handler
  " (happens when dropping a file on gvim).
  autocmd BufReadPost *
    \ if line("'\"") >= 1 && line("'\"") <= line("$") |
    \   exe "normal! g`\"" |
    \ endif

  augroup END

else

  set autoindent		" always set autoindenting on

endif " has("autocmd")

" Convenient command to see the difference between the current buffer and the
" file it was loaded from, thus the changes you made.
" Only define it when not defined already.
if !exists(":DiffOrig")
  command DiffOrig vert new | set bt=nofile | r ++edit # | 0d_ | diffthis
		  \ | wincmd p | diffthis
endif

if has('langmap') && exists('+langnoremap')
  " Prevent that the langmap option applies to characters that result from a
  " mapping.  If unset (default), this may break plugins (but it's backward
  " compatible).
  set langnoremap
endif


" Add optional packages.
"
" The matchit plugin makes the % command work better, but it is not backwards
" compatible.
"packadd matchit
" ctags setting
set tags=./tags;
set tags+=~/.vim/tags


"---------------------------
" --- CTRL-P settings ------
"---------------------------
let g:ctrlp_user_command = 'find %s -type f'
"let g:ctrlp_custom_ignore = '\v[\/]\.(git|hg|svn)$'
let g:ctrlp_custom_ignore = {
	\ 'dir':  '\v[\/]\.(git|hg|svn|log|wlf)$',
	\ 'file': '\v\.(exe|so|dll)$',
	\ 'link': 'SOME_BAD_SYMBOLIC_LINKS',
	\ }
" No limit of files
let g:ctrlp_max_files = 0

---------------------------------------------------------------------------------------
----->            #      cshrc                      <-------------------------------------

#!/bin/csh -w
## Add these lines to your ~/.cshrc.mine file on the linux grace machines...
## don't worry too much about what they mean.

## Colors!
## 30 - black
## 31 - red
## 32 - green
## 33 - yellow
## 34 - blue
## 35 - magenta
## 36 - cyan
## 37 - white
## 0 - normal
## 1 - bold
## 2 - normal again
## 3 - background color
## 4 - underline the text
## 5 - blinking

set     red="%{\033[1;31m%}"
set   green="%{\033[0;32m%}"
set  yellow="%{\033[1;33m%}"
set    blue="%{\033[1;34m%}"
set magenta="%{\033[1;35m%}"
set    cyan="%{\033[1;36m%}"
set   white="%{\033[0;37m%}"
set     end="%{\033[0m%}" # This is needed at the end... :(

## Setting the actual prompt.  I made two separate versions for you to try, pick
## whichever one you like better, and change the colors as you want.  Just don't
## mess with the ${end} guy in either line...  Comment out or delete the prompt you don't use.

#set prompt="${green}%n${blue}@%m ${white}%~ ${green}%%${end} "
#set prompt="[${green}%n${blue}@%m ${white}%~ ]${end} "

set filec
set autolist ambiguous

#. /etc/profile.d/vte.sh

alias dvew 'dve -full64 -vpd'
alias g 'gvim -p'
alias gd 'gvimdiff '

#module unload synopsys/vcs/L-2016.06-1
#module load synopsys/vcs/VCSMX_2017_03_64bit_OPT_LINUX.Apr-22-2017
#module show <module_name>
#module list
#module help
#setenv chip 'block/chip/'
#setenv ct 'block/chip/tests'
#setenv ctl 'block/chip/run/logs'
#setenv ctrl 'block/chip/runOptimize/logs'
#setenv DISPLAY 'vnc4.acacia.local:2'
#setenv host 'block/host_if/'
#setenv ht 'block/host_if/tests'
#setenv htl 'block/host_if/run/logs'
#setenv htrl 'block/host_if/runOptimize/logs'

#set prompt="\n%{\033[0;32m%}%n@%m:%{\033[0;33m%}%~%{\033[1;30m%}>%{\033\[1;37m%}$end "
#cd `cat ~/scripts/path_back`

setenv UVM_HOME "/tools/mentor/questa/10.5c/questasim/verilog_src/uvm-1.2/"

setenv scrpt "/home/milanp/scripts"

setenv COM1_REG "/regression-data/fpga1/COM1_RESULT_POST_TIA"
setenv MON1_REG "/regression-data/fpga1/MON1_RESULT_POST_TIA"
setenv scrpt '/home/mparmar/scripts'
setenv UVM_HOME '/tools/mentor/questa/10.5c/questasim/verilog_src/uvm-1.2/'
setenv yyy_PATH "/home/milanp/Desktop/"
setenv trunk_path "$yyy_PATH/trunk"

alias CTAGS_SET "cd $trunk_path ; find . -name '*.sv' -o -name '*.svh' | ctags -L -;cp tags ~/.vim/"

# echo "hi 7" # debug
setenv ps_vsim `ps -aux | grep "milan.*vsim" | awk '{print $2, $9, $10, $22 $23 $24 $25 $26 $27 $28}'`
alias sm 'source /home/milanp/.cshrc'
alias svir 'svn info | grep Revision'
alias svnm 'svn st | grep "^M"'
alias svnst "svn st | grep -v '^?'"
alias svnd 'svn diff'
alias svnc 'svn commit -m'
alias svnr 'svn revert'
alias svnupf 'svn up --accept tf'

alias svnlog "svn log --verbose -r \!:1"

#echo "hi 6" # debug
alias urg_home 'setenv VCS_HOME /tools/synopsys/vcs/L-2016.06-1/linux64/'
alias tkd 'tkdiff'
alias verp "echo `pwd` | sed 's/verif.*/verif/g'"

#cd aliases
alias trunk "cd $trunk_path" 
alias common "cd $trunk_path/common" 

alias run "make clean;make compile_device;make "
alias compile "make clean;make compile_device"

alias greprl "grep -rl"

alias dlog 'find . -name "*.ucdb" -exec rm -rf {} \;; find . -name "*.log" -exec rm -rf {} \;; find . -name "*.wlf" -exec rm -rf {} \;;'

#alias cenv	"cd $trunk_path/zzz_COMMON/nm_fpga1_base/Verification/env/; ls"
alias com1	"cd $trunk_path/zzz_NM/NM_COM1;source startfile;cd $trunk_path/zzz_NM/NM_COM1/Verification/"


#echo "hi 5" # debug
alias com_zzz	"cd $trunk_path/PLD_AN_COMMON; ls"
alias compile	"make clean;make compile_device | tee compile.log"
alias cpser	"cp \!:1 /home/shared/xxx_REGRESSION_DATA/POST_SOF2/\!:2"
alias cpser8	"cp \!:1 /home-ahdlnx8/shared/xxx_REGRESSION_DATA/POST_SOF2/\!:2"
alias ctb	    "cd $trunk_path/zzz_COMMON/nm_fpga1_base/Verification/tb_top; ls"
alias ctest	"cd $trunk_path/zzz_COMMON/nm_fpga1_base/Verification/tests/; ls"
alias desdb	"ls -ltr log |  grep '_design.db' | tail -n1 |rev | cut -f1 -d ' '|rev"
alias dlog	'find . -name "*.ucdb" -exec rm -rf {} \;; find . -name "*.log" -exec rm -rf {} \;; find . -name "*.wlf" -exec rm -rf {} \;;find . -name "*.dma" -o -name "*.htm" -o -name "*.html" -o -name "*.tar.gz" -exec rm -rf {} \;; '
alias dvew	"dve -full64 -vpd"
alias egrep	"egrep --color=auto"
alias envi	"cd env;ls"
alias fcov	"vcover report -html -details "
alias fgrep	"fgrep --color=auto"
alias fn	    "find . -name"
alias free	"df -ahl /home"
alias funcov	"cd env/functional_coverage;ls"
alias g	    "gvim -p"
alias gd	    "gvimdiff "
alias gfl	    "/home/milanp/scripts/gfile.sh"
alias gm	    'grep "\^-"'
alias gp	    'grep "\^+"'
alias gr	    'grep -r --include=\*.{sv,svh}'
alias grep	"grep --color=auto"
alias grev	'grep -v "vhd\|log\|csv\|xls\|svn\|doc\|scripts\|db\|report\|work\|_up"'
alias grl	    "find . -name '*.sv' -o -name '*.svh' | xargs grep -rl"
alias gsv	    'grep ".*.sv\$\|.*.svh\$"'
alias gvhd	"find . -name '*.vhd'| xargs grep -rl"
alias lld	    "ls -d .* --color=auto"
alias ll	    "ls -lartha"
alias lll	    "ls -lartha \!:1 | tail -n10"
alias ls	    "ls --color=auto"
alias mclean	"com1; sim; make clean; mon1; sim; make clean; com2; sim; make clean; mon2; sim; make clean; com3; sim; make clean; mon3; sim; make clean;"
alias mcmd	"/home/milanp/scripts/add_cmd.sh"


#echo "hi 4" #debug
alias mylic	"lmstat -a | grep milanp"

alias pat1	"echo '' > /home/milanp/path_var"
alias pat2	"echo '2' > /home/milanp/path_var"
alias pat3	"echo '3' > /home/milanp/path_var"
alias permit	"chmod +777 -Rf /home-ahdlnx8/shared/xxx_REGRESSION_DATA/TIA_VPRD_REVIEW_INPUTBASLINE"
alias pred	"cd env/predictor;ls"
alias pw	    "echo `pwd` > ~/scripts/path_back"

alias run	"/home/milanp/scripts/run.sh "
alias runa	"make TEST=\!:1 | tee temp.log"
alias runc	"make compile_tb"
alias sanity	"mon1; cd sim; make TEST=fpga1_mon_sanity_test LOG_NAME=sanity & com1; cd sim; make TEST=fpga1_com_sanity_test LOG_NAME=sanity & com2; cd sim; make TEST=fpga2_com_sanity_test LOG_NAME=sanity & mon2; cd sim; make TEST=fpga2_mon_sanity_test LOG_NAME=sanity & mon3; cd sim; make TEST=fpga3_mon_sanity_test LOG_NAME=sanity & com3; cd sim; make TEST=fpga3_com_sanity_test LOG_NAME=sanity ;"

alias sanity_check	"mon1; cd sim; tail -n5 */sanity.log & com1; cd sim; tail -n5 */sanity.log & mon2; cd sim; tail -n5 */sanity.log & com2; cd sim; tail -n5 */sanity.log & mon3; cd sim; tail -n5 */sanity.log & com3; cd sim; tail -n5 */sanity.log ;"
#echo "hi 1"  #debug

alias sc	    "svn commit -m"
alias scb	    "cd env/scoreboard;ls"

alias scomit	"tee temp_logs ; history | tail -n1 | grep -v 'history' | sed 's/.*svn/svn/g' >> ~/scripts/commit_data ; cat temp_logs >> ~/scripts/commit_data"
alias scommit	"/home/shared/scripts/email.sh"

alias sd	    "svn diff"
alias seqlib	"cd env/seq_libs;ls"
alias slog	    "svn log"
alias sm	    'svn st | grep "^M"'
alias som	    "source $HOME/.cshrc"
alias sr	    "svn revert"
alias sst	    "svn st | grep -v '^?'"

#echo "hi 2" #debug
alias stag	'echo svn copy \"http://svn.al-numero.com/svn/AN_xxx/trunk\" \"http://svn.al-numero.com/svn/AN_xxx/tags/sprint2_r1785_05_08_2018\" -m \"Tagging the sprint2 update for 8th May 2018\"'
alias sup	"svn up| tee `date +"%Y_%m_%d_%I_%M_%p"`_up"
alias supf	"svn up --accept tf"
alias svir	"svn info | grep Revision"
alias svnst	"svn st | grep '^?'"
alias tbtop	"cd tb_top;ls"
alias teel	"tee temp_log"
alias tests	"cd tests;cd test_seqs;ls"
alias tkd	"tkdiff"
alias trunk	"cd $trunk_path;find . -name '*.sv' -o -name '*.svh' | ctags -L -;cp tags ~/.vim/;cd $trunk_path"

#echo "hi 3" #debug
alias ulog	"ls -ltr log |  grep 'log' | tail -n1 |rev | cut -f1 -d ' '|rev"
alias urg_home "setenv VCS_HOME /tools/synopsys/vcs/L-2016.06-1/linux64/"
alias uwav	"ls -ltr log|  grep 'wlf' | tail -n1 |rev | cut -f1 -d ' '|rev"
alias vcov	"vsim -viewcov "
alias verp	"echo /home/milanp | sed 's/verif.*/verif/g'"
alias vi	    "vim"

alias visu_db	"mon1; sim; make TEST=fpga1_mon_sanity_test VISUALIZER=1 LOG_NAME=sanity & com1; sim; make TEST=fpga1_com_sanity_test VISUALIZER=1 LOG_NAME=sanity & "
#com2; sim; make TEST=fpga2_com_sanity_test VISUALIZER=1 LOG_NAME=sanity & mon2; sim; make TEST=fpga2_mon_sanity_test VISUALIZER=1 LOG_NAME=sanity & mon3; sim; make TEST=fpga3_mon_sanity_test VISUALIZER=1 LOG_NAME=sanity & com3; sim; make TEST=fpga3_com_sanity_test VISUALIZER=1 LOG_NAME=sanity ;"

alias wav	    "vsim -view"
alias wavdb	"ls -ltr log |  grep '_wave.db' | tail -n1 |rev | cut -f1 -d ' '|rev"
alias zent	"zenity --info --text="

alias gerr 'grep "M_ERR" \!:1 | grep "[^.]*CHECK" -ow | sort -u'
alias gpass 'grep "TEST_RESULT : PASS" '
alias gfail 'grep "TEST_RESULT : FAIL" '
alias one_line "perl -pe 's/\n/ /g'"
alias col "awk '{print $ \!:1}'"
alias servc 'scp -r \!:1 \!:2@192.168.20.\!:3\:/home/\!:2'
alias rm_pass 'cd log;grep "TEST_RESULT : PASS" *.log -l | sed 's/\.log/.wlf/g' | xargs rm -r'
alias open_vis 'vis -designfile */sanity_design.db -wavefile */sanity_wave.db &'
#echo "hi 9" #debug

#------ Useful Commands---------
#svn_rev_grep=`grep "^r" | awk 'NR==1 || NR==2' | grep '^r[0-9]*' -ow | sed 's/r//g' | perl -pe 's/\n/:/g' | sed 's/:$//g'`
#xml2ucdb -> xml2ucdb -format Excel -ucdbfilename testplan.ucdb com1_testplan.xml

--------------------------------------------------------------------------------------------
------------>                 New file                                <---------------------


