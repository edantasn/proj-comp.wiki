# Introdução
Compiladores são programas complexos que visam a modificação de um código fonte escrito em alto nível (entendível por humanos) para código de maquina. Para fazer isso eles trabalham em diversas etapas na transformação do código original. As etapas se desdobram na criação de um parser em conjunto com uma tabelas de símbolos, criação de uma arvore de analise sintática (ADA), conversão desta para uma Arvore de analise Semântica (ASA), modificação dos expressões para a notação polonesa (NP), geração de código intermediário (GCI), geração de código objeto (GCO), otimização e por fim a interpretação desse código objeto por uma p-code machine, que é capaz de gerar os comandos em assembler interpretados pela máquina.

Este projeto se foca na criação de um analisador léxico e semântico com o uso de Flex e Bison, e posterior impressão de uma arvore sintática e-naria.

# Analisador Léxico
## A linguagem de apoio
A linguagem C é uma linguagem de programação de proposito geral, estruturada, imperativa e procedural, além de ser uma das mais populares. Escolhemos C devido a possuir já experiência com a mesma, facilitando adaptação ao código necessário e para adaptação dos tokens.

