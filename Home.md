# Tarefa 01 - Breaking Cryptography

O método utilizado para descobrir a chave dos arquivos `3CWp9sI1` e `SgTAPSra` foi o de **histograma**, utilizando o código abaixo para descobrir a frequência dos caracteres:
```python
    import sys

    def histogram(s):
        d = dict()
        v = s.split(' ')
        for c in v:
            if c not in d:
                d[c] = 1
            else:
                d[c] += 1

        return d

    def print_hist(h):
        for c in h:
            print (c, h[c])

    def bin_to_ascii(string_b):
        string_ascii = ''
        for c in string_b:  
            string_ascii += f'{c}' + ' '
        return string_ascii

    def main():
        file = sys.argv[1]                                                      # atribui à variavel file o arquivo passado como parâmetro

        string_b = ''

        with open(file, 'rb') as f:
            string_b = f.read()                                                 # lê o arquivo

        string_ascii = bin_to_ascii(string_b)                                   # converte a string de binario para ascii

        h = histogram(string_ascii)                                             # faz o histograma da string

        print_hist(h)                                                           #printa o histograma
        #print_hist(dict(sorted(h.items(), key=lambda x:x[1], reverse=True)))   #printa o histograma ordenado



    main()
```
### 3CWp9sI1

Usando o código acima no `3CWp9sI1`, temos a lista de caracteres e suas ocorrências:
```
...
168 45
115 3097
152 134
165 109
148 112
159 89
...
```

O caractere 115, referente ao `s` na tabela ASCII, é o que se repete mais vezes, com `3097` ocorrências.

Então, podemos presumir que a chave usada para cifrar o arquivo `3CWp9sI1` é `115`. 
Utilizando essa chave no `caesar.c` obtemos o arquivo ``decrypted_files/3CWp9sI1.decrypt``, uma cópia do **GNU General Public License**

### SgTAPSra

Usando o mesmo código do arquivo anterior, obtemos a lista de caracteres e suas ocorrências:

```
...
173 1525
167 243
99 1275
98 2737
97 40511
100 630
159 57
193 166
194 659
161 620
201 507
152 95
...
```
O caractere 97, equivalente ao ``a`` na tabela ASCII, ocorre ``40511`` vezes.
Utilizando essa chave para decifrar o arquivo com o ``caesar.c``, obtemos o arquivo ``decrypted_files/SgTAPSra``, o programa **ls**.


### vevxaYL8

O método utilizado para descobrir a chave desse arquivo foi um pouco diferente. Apesar de ser possível usar o histograma, a chave usada para cifrar o arquivo não está entre os caracteres mais frequentes.
```
40 31
48 31
30 30
38 30
89 28
76 27
28 26
160 26
136 26
152 25
...
```

Então, podemos utilizar o método de **brute-force**, testando todas as possíveis chaves e lendo o arquivo resultante com o programa ``file``:

```python
    import os
    import sys

    def main():
        if len(sys.argv) != 2:
            print('''Uso: scrypt.py [arquivo]''')
        else:
            file = sys.argv[1]
            for i in range(257):
                os.system(f'./caesar -{i} {file} > out.out')
                os.system(f"echo 'key: {i}' && file out.out") 
    main()
```

Usando o script acima e deletando as entradas que contém apenas ``data``, temos:

```
key: 24
out.out: bzip2 compressed data, block size = 900k

key: 106
out.out: SysEx File - Fender

key: 111
out.out: DOS executable (COM)

key: 113
out.out: DOS executable (COM)

key: 148
out.out: OpenPGP Public Key

key: 149
out.out: OpenPGP Secret Key

key: 162
out.out: COM executable for DOS

key: 191
out.out: OpenPGP Public Key
key: 192
out.out: OpenPGP Public Key
key: 193
out.out: OpenPGP Public Key
key: 194
out.out: OpenPGP Public Key
key: 195
out.out: PGP Secret Sub-key -
key: 196
out.out: OpenPGP Secret Key
key: 197
out.out: OpenPGP Secret Key
key: 198
out.out: OpenPGP Secret Key

key: 206
out.out: DOS executable (COM, 0x8C-variant)
```
Testando a primeira opção e descomprimindo com ``bzip2 -dk [arquivo]``, obtemos um ``[arquivo].out``. Lendo o conteúdo desse arquivo, podemos ver que se trata de um arquivo **xml**.