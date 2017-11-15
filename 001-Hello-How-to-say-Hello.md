# How to say Hello
***
This is the code we'll be looking at.
`
section .data
        welcome db "Hello, World!",0x0a
        welcomeLength equ $ - welcome

section .text
global  _start

_start:
        mov rax,4
        mov rbx,1
        mov rcx,welcome
        mov rdx,welcomeLength
        int 0x80
        mov rax, 1
        mov rbx, 0
        int 0x80
`
To start off, I'll assume you are using Linux, know how to use the basics of a terminal, etc. If not, I'll add a wiki page for that..