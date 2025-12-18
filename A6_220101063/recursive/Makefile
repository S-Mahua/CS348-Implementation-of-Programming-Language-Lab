a.out: lex.yy.c
	gcc lex.yy.c -lfl

lex.yy.c: a6nit_220101062.l 
	flex a6nit_220101062.l 

clean: 
	rm a.out 
	rm -f lex.yy.c
	rm output.txt

run: 
	./a.out a6_220101062_test.mc > output.txt