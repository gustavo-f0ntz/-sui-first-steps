# Tipos primitivos

## Executando o tutorial

> :information_source: Lembre-se de que você deve navegar no seu terminal para este diretório:
>```sh
>cd backend/03_tipos_primitivos
>```

Acesse seu terminal e execute o seguinte comando:

```sh
sui move test
```

Você deve obter o seguinte resultado:
```sh
INCLUDING DEPENDENCY Bridge
INCLUDING DEPENDENCY SuiSystem
INCLUDING DEPENDENCY Sui
INCLUDING DEPENDENCY MoveStdlib
BUILDING Tipos primitivos
Running Move unit tests
[debug] 1
[debug] 2
[debug] 3
[debug] 1123456
[debug] 51966
[debug] 3200187904
[debug] true
[debug] false
[debug] true
[debug] false
[ PASS    ] suiz3::tipos_primitivos::teste
Test result: OK. Total tests: 1; passed: 1; failed: 0
```

## Tutorial

### Inteiros (Integers)

Move suporta seis tipos de inteiros sem sinal: `u8`, `u16`, `u32`, `u64`, `u128` e `u256`. Os valores desses tipos vão de 0 a um máximo que depende do tamanho do tipo.

|Tipo|Intervalo de valor|
|---|---|
| Inteiro de 8-bits sem sinal, `u8` | 0 a 2<sup>8</sup> -1 |
| Inteiro de 16-bits sem sinal, `u16` | 0 a 2<sup>16</sup> -1 |
| Inteiro de 32-bits sem sinal, `u32` | 0 a 2<sup>32</sup> -1 |
| Inteiro de 64-bits sem sinal, `u64` | 0 a 2<sup>64</sup> -1 |
| Inteiro de 128-bits sem sinal, `u128` | 0 a 2<sup>128</sup> -1 |
| Inteiro de 256-bits sem sinal, `u256` | 0 a 2<sup>256</sup> -1 |

### Valores literais (literals)

Os valores literais para esses tipos são especificados como uma sequência de dígitos (por exemplo, `123`) ou como literais hexadecimais, por exemplo, `0xAA`. O tipo do literal pode ser adicionado opcionalmente como um sufixo, por exemplo, `123u8`. Se o tipo não for especificado, o compilador tentará inferi-lo do contexto em que o literal é usado. Se o tipo não puder ser inferido, assume-se que seja `u64`.

Literais numéricos podem ser separados por sublinhados para agrupá-los e facilitar a leitura. (por exemplo,`1_234_5678`, `1_000u128`, `0xAB_CD_12_35`).

Se um literal for muito grande para o intervalo de tamanho especificado (ou inferido), um erro é gerado.

### Operações aritméticas

Para todas essas operações, ambos os argumentos (os operandos esquerdo e direito) devem ser do mesmo tipo. Se você precisar operar inteiros de tipos diferentes, terá que converter um deles primeiro.

Todas as operações aritméticas abortam em vez de se comportarem como inteiros matemáticos não se comportariam (por exemplo, overflow, underflow, divisão por zero).

|Sintaxe|Operação|Aborta se...|
|---|---|---|
|+| Adição | O resultado é muito grande para o tipo de dado. |
|-| Subtração | O resultado é menor que `0` |
|*| Multiplicação | O resultado é muito grande para o tipo de dado. |
|/| Divisão | O divisor é `0` |
|%| Módulo | O divisor é `0` |

### Comparações

Os tipos inteiros são os *únicos* tipos em Move que podem usar os operadores de comparação. Ambos os argumentos devem ser do mesmo tipo. Se você precisar comparar inteiros de tipos diferentes, terá que converter um deles primeiro.

|Sintaxe|Operação|
|---|---|
|<| Menor que |
|>| Maior que |
|<=| Menor ou igual que |
|>=| Maior ou igual que |

### Igualdades

Ambos os argumentos devem ser do mesmo tipo. Se você precisar comparar inteiros de tipos diferentes, terá que converter um deles primeiro.

|Sintaxe|Operação|
|---|---|
|==| Igual|
|!=| Não igual|

### Conversão (Cast)

Tipos inteiros de um tamanho podem ser convertidos em tipos inteiros de outro tamanho. Os inteiros são os *únicos* tipos de Move que suportam a conversão.

As conversões não truncam. A conversão abortará se o resultado for muito grande para o tipo especificado.

---

## 🎯 Mini Desafio: Calculadora de Tipos Primitivos

Hora de praticar operações aritméticas, comparações e conversões de tipos! Vamos criar uma mini calculadora.

### 📝 Objetivo
Criar funções de teste que demonstram operações matemáticas, comparações lógicas e conversões entre tipos primitivos.

### 🚀 Passos do Desafio

#### **Passo 1: Criar constantes matemáticas** ⭐
Adicione constantes que serão usadas em cálculos:
```move
const BONUS_BASE: u64 = 50;
const MULTIPLICADOR: u8 = 3;
const NIVEL_MAXIMO: u16 = 100;
```

#### **Passo 2: Criar sua calculadora de pontos** ⭐⭐
Crie uma função `calcular_pontos()` que:

1. **Declare variáveis** para pontos iniciais (`u64`) e multiplicador local (`u8`)
2. **Calcule** o total de pontos: `pontos_iniciais * (multiplicador as u64) + BONUS_BASE`
3. **Use conversão (cast)** para fazer a multiplicação entre tipos diferentes
4. **Imprima** o resultado

```move
#[test]
fun calcular_pontos() {
    use std::debug::print;
    
    let pontos_iniciais: u64 = 100;
    let multiplicador: u8 = MULTIPLICADOR;
    
    // Conversão necessária: u8 -> u64
    let total = pontos_iniciais * (multiplicador as u64) + BONUS_BASE;
    print(&total); // [debug] 350
}
```

#### **Passo 3: Sistema de níveis e experiência** ⭐⭐⭐
Crie uma função `sistema_nivel()` que usa comparações:

1. **Declare** `experiencia: u64 = 850`
2. **Use operações** para calcular o nível: `experiencia / 100`
3. **Compare** se o nível atingiu o máximo usando `>=`
4. **Use operador lógico** `&&` para verificar múltiplas condições
5. **Imprima** os resultados booleanos

```move
#[test]
fun sistema_nivel() {
    use std::debug::print;
    
    let experiencia: u64 = 850;
    let nivel_atual = experiencia / 100; // 8
    
    // Conversão para comparar com NIVEL_MAXIMO
    let nivel_maximo = nivel_atual >= (NIVEL_MAXIMO as u64);
    print(&nivel_maximo); // [debug] false
    
    // Verificar se está entre nível 5 e 10
    let nivel_intermediario = nivel_atual >= 5 && nivel_atual <= 10;
    print(&nivel_intermediario); // [debug] true
}
```

#### **Passo 4: Calculadora de tipos mistos** ⭐⭐⭐
Crie `calculadora_avancada()` que trabalha com diferentes tamanhos de inteiros:

1. **Declare** variáveis de tipos diferentes: `u8`, `u16`, `u32`, `u64`
2. **Faça conversões** entre eles
3. **Realize operações** matemáticas
4. **Use literais hexadecimais** em pelo menos uma variável

```move
#[test]
fun calculadora_avancada() {
    use std::debug::print;
    
    // Diferentes tipos de inteiros
    let pequeno: u8 = 50;
    let medio: u16 = 1000;
    let grande: u32 = 50_000;
    let hex_valor: u32 = 0xFF; // 255 em decimal
    
    // Conversões e operações
    let soma_convertida = (pequeno as u32) + (medio as u32) + grande;
    print(&soma_convertida); // [debug] 51050
    
    // Operações com hexadecimal
    let resultado_hex = hex_valor * 2;
    print(&resultado_hex); // [debug] 510
    
    // Módulo e divisão
    let resto = grande % 1000;
    print(&resto); // [debug] 0
}
```

#### **Passo 5: Lógica booleana avançada** ⭐⭐⭐⭐
Crie `logica_booleana()` para praticar operadores lógicos:

```move
#[test]
fun logica_booleana() {
    use std::debug::print;
    
    let pontos = 150;
    let nivel = 10;
    let tem_bonus = true;
    
    // Combinando comparações e operadores lógicos
    let pode_evoluir = pontos >= 100 && nivel >= 5;
    print(&pode_evoluir); // [debug] true
    
    let precisa_melhorar = pontos < 100 || nivel < 5;
    print(&precisa_melhorar); // [debug] false
    
    let condicao_especial = tem_bonus && (pontos > 100 || nivel > 15);
    print(&condicao_especial); // [debug] true
    
    let inverso = !tem_bonus;
    print(&inverso); // [debug] false
}
```

### ✅ Como testar seu código

1. Salve o arquivo `sources/tipos_primitivos.move`
2. No terminal, execute:
```sh
sui move test
```

3. Todas as 4 funções de teste devem passar!

### 🎓 Pontos de aprendizado
Ao completar este desafio, você terá praticado:
- ✅ Trabalhar com diferentes tamanhos de inteiros (`u8`, `u16`, `u32`, `u64`)
- ✅ Realizar operações aritméticas (+, -, *, /, %)
- ✅ Usar operadores de comparação (<, >, <=, >=, ==, !=)
- ✅ Aplicar operadores lógicos (&&, ||, !)
- ✅ Fazer conversões (cast) entre tipos: `(valor as tipo)`
- ✅ Usar literais hexadecimais (0xFF, 0xCAFE)
- ✅ Usar separadores de dígitos com `_` para melhorar legibilidade
- ✅ Combinar múltiplas operações em expressões complexas

### 💡 Desafio Extra
Crie uma função que simula um sistema de recompensas:
- Calcule pontos baseado em: `(nivel * 10) + (experiencia / 5)`
- Adicione bônus de 50% se `nivel > 10`
- Verifique se o jogador merece um "achievement" especial quando `pontos >= 500`
- Use pelo menos 3 tipos diferentes de inteiros
- Imprima todos os resultados intermediários

### ⚠️ Importante
Lembre-se: em Move, operações aritméticas **abortam** (param a execução) se:
- Ocorrer overflow (resultado muito grande para o tipo)
- Ocorrer underflow (resultado negativo em tipos sem sinal)
- Divisão ou módulo por zero

Sempre verifique os limites dos seus tipos!

---

**Parabéns! 🎉** Você dominou os tipos primitivos do Move e está pronto para estruturas mais complexas!

|Sintaxe|Operação|Aborta se...|
|---|---|---|
|`(e as T)`| Converte a expressão inteira `e` em um inteiro de tipo `T`| `e` é muito grande para ser representado como `T`|

### Bool

`bool` é o tipo primitivo de Move para valores booleanos verdadeiro e falso. Os literais para bool são `true` ou `false`. `bool` suporta três operações lógicas:

|Sintaxe|Descrição|Expressão equivalente|
|---|---|---|
|`&&`|Comparação lógica **and**.|`p && q` é equivalente a `if (p) q else false`|
|`\|\|`|Comparação lógica **or**.|`p \|\| q` é equivalente a `if (p) true else q`|
|`!`|Negação lógica|`!p` é equivalente a `(p) false else true`|

## Lendo os recursos do tutorial

Você pode encontrar a documentação para este tutorial dentro do arquivo `sources/tipos_primitivos.move`. Cada uma das declarações tem um comentário para ajudá-lo a entender cada um dos tópicos abordados.

## Desafio

* Declare 1 valor inteiro **constante** com qualquer valor que você queira.
* Declare 1 variável inteira com qualquer valor que você queira.
* Imprima ambos os números.
* Declare uma variável que compare se esses números são iguais.
* Declare uma variável que compare se o 1º número é maior que o segundo.
* Declare uma variável que compare if as 2 comparações anteriores são verdadeiras.
* Imprima o resultado desta última variável.

> :information_source: Lembre-se de salvar suas alterações no arquivo para posteriormente fazer o `push` para o seu repositório do **Github**.
