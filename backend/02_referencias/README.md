# Referências

Move tem dois tipos de referências: imutáveis `&` e mutáveis `&mut`. As referências imutáveis são somente de leitura e não podem modificar seu valor (ou qualquer um de seus campos). As referências mutáveis permitem modificações através de uma escrita por meio dessa referência. O sistema de tipos de Move impõe uma disciplina de propriedade (`ownership`) que evita erros de referência.

## Executando o tutorial

> :information_source: Lembre-se de que você deve navegar no seu terminal para este diretório:
>```sh
>cd backend/02_referencias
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
BUILDING Referencias
Running Move unit tests
[debug] 1
[debug] 7
[debug] 1
[debug] 1
[debug] 1
[debug] 20
[debug] 20
[ PASS    ] suiz3::referencias::teste
Test result: OK. Total tests: 1; passed: 1; failed: 0
```

## Tutorial

### Operadores

Você deve ter notado que nas lições anteriores, para usar um valor, como nas funções para imprimir no console, um *ampersand* `&` é colocado antes das variáveis. Isso é o que chamamos de referência. Se removermos esse símbolo, o compilador indicará um erro, pois a variável não pertence a esse escopo, ou seja, precisamos dizer ao compilador que a função `print` vai "pegar emprestado" esse valor para poder usá-lo.

Move fornece operadores para criar e estender referências, bem como para converter uma referência mutável em uma imutável. Usaremos a notação `e: T` para "expressão" `e` tem tipo `T`.

|Sintaxe|Tipo|Descrição|
|---|---|---|
|`&e` | `&T` onde `e: T` e `T` é um tipo não referenciado.| Cria uma referência **imutável** de `e`.|
|`&mut e` | `&mut T` onde `e: T` e `T` é um tipo não referenciado.|	Cria uma referência **mutável** de `e`.|
|`&e.f` | `&T` onde `e.f: T` | Cria uma referência **imutável** para o campo `f` da `struct` `e`.|
|`&mut e.f` |	`&mut T` onde `e.f: T` |	Cria uma referência **mutável** para o campo `f` da `struct` `e`.|
| `freeze(e)` |	`&T` onde `e: &mut T` | Converte a referência **mutável** `e` para uma referência **imutável**.

### Lendo e escrevendo através de referências

Tanto as referências mutáveis quanto as imutáveis podem ser lidas para produzir uma cópia do valor referenciado.

Apenas as referências mutáveis podem ser escritas. Uma escrita *x = v descarta o valor armazenado anteriormente em x e o atualiza com v.

|Sintaxe|Tipo|Descrição|
|---|---|---|
| `*e` | `T` onde `e` é `&T` ou `&mut T` | Lê o valor apontado por `e` |
|`*e1 = e2` | `()` onde `e1: &mut T` e `e2: T` | Atualiza o valor de `e1` com o de `e2` |

## Lendo os recursos do tutorial

Você pode encontrar a documentação para este tutorial dentro do arquivo `sources/referencias.move`. Cada uma das declarações tem um comentário para ajudá-lo a entender cada um dos tópicos abordados.

---

## 🎯 Mini Desafio: Dominando Referências

Agora você vai explorar o poder das referências em Move! Este desafio vai testar seu entendimento sobre ownership e mutabilidade.

### 📝 Objetivo
Criar uma função de teste que demonstra o uso correto de referências imutáveis e mutáveis, além de entender como elas afetam os valores originais.

### 🚀 Passos do Desafio

#### **Passo 1: Criar uma constante** ⭐
Adicione uma constante que será usada como valor inicial:
```move
const VALOR_INICIAL: u64 = 100;
```

#### **Passo 2: Criar sua função de teste** ⭐⭐
Crie uma nova função chamada `meu_teste_referencias()` com o atributo `#[test]`:

```move
#[test]
fun meu_teste_referencias() {
    // Seu código aqui
}
```

#### **Passo 3: Trabalhar com referências imutáveis** ⭐⭐
Dentro da sua função:

1. **Declare uma variável** `saldo` com o valor da constante `VALOR_INICIAL`
2. **Crie uma referência imutável** `ref_saldo` para `saldo`
3. **Imprima ambos** os valores e observe que são iguais
4. **Crie múltiplas referências** imutáveis da mesma variável (sim, isso é permitido!)

```move
let saldo = VALOR_INICIAL;
let ref_saldo = &saldo;
print(ref_saldo);

let outra_ref = &saldo;
print(outra_ref);
```

#### **Passo 4: Trabalhar com referências mutáveis** ⭐⭐⭐
Agora vamos modificar valores através de referências:

1. **Declare uma variável mutável** `pontos` com valor `50`
2. **Crie uma referência mutável** `ref_pontos` para `pontos`
3. **Modifique o valor** através da referência usando o operador `*`: `*ref_pontos = *ref_pontos + 25;`
4. **Imprima** tanto a referência quanto o valor original
5. **Observe** que o valor original também mudou!

#### **Passo 5: Converter mutável para imutável** ⭐⭐⭐
Pratique o uso da função `freeze()`:

1. **Crie uma variável** `nivel` com valor `1`
2. **Crie uma referência mutável** `ref_nivel`
3. **Aumente o nível** através da referência: `*ref_nivel = *ref_nivel + 1;`
4. **Use freeze()** para converter a referência mutável em imutável
5. **Imprima** o resultado

#### **Exemplo de solução completa:**
```move
#[test]
fun meu_teste_referencias() {
    use std::debug::print;
    
    // Passo 3: Referências imutáveis
    let saldo = VALOR_INICIAL;
    let ref_saldo = &saldo;
    print(ref_saldo); // [debug] 100
    
    let outra_ref = &saldo;
    print(outra_ref); // [debug] 100
    
    // Passo 4: Referências mutáveis
    let pontos = 50;
    let ref_pontos = &mut pontos;
    *ref_pontos = *ref_pontos + 25; // Modificando através da referência
    print(ref_pontos); // [debug] 75
    print(&pontos); // [debug] 75 - O original também mudou!
    
    // Passo 5: Freeze - convertendo mutável para imutável
    let nivel = 1;
    let ref_nivel = &mut nivel;
    *ref_nivel = *ref_nivel + 1;
    
    let ref_nivel_imutavel = freeze(ref_nivel);
    print(ref_nivel_imutavel); // [debug] 2
}
```

### ✅ Como testar seu código

1. Salve o arquivo `sources/referencias.move`
2. No terminal, execute:
```sh
sui move test
```

3. Todos os testes devem passar!

### 🎓 Pontos de aprendizado
Ao completar este desafio, você terá praticado:
- ✅ Criar referências imutáveis com `&`
- ✅ Criar referências mutáveis com `&mut`
- ✅ Ler valores através de referências
- ✅ Modificar valores usando `*referencia = novo_valor`
- ✅ Entender que referências mutáveis alteram o valor original
- ✅ Usar `freeze()` para converter referências mutáveis em imutáveis
- ✅ Compreender o sistema de ownership do Move

### 💡 Experimento Extra
Tente criar duas referências mutáveis para a mesma variável ao mesmo tempo:
```move
let valor = 10;
let ref1 = &mut valor;
let ref2 = &mut valor; // Isso vai gerar um erro!
```

**Por quê?** Move impõe que apenas uma referência mutável pode existir por vez para evitar condições de corrida e garantir segurança de memória!

---

**Parabéns! 🎉** Você agora entende um dos conceitos mais importantes do Move: o sistema de referências e ownership!
