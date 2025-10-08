```markdown
# Factory Method

O Factory Method é um padrão de criação de software que define a interface para criar objetos, mas permite que as 
subclasses decidam quais objetos criar. Em vez de chamar o construtor diretamente, o cliente chama um método de fábrica 
que retorna um objeto do tipo desejado.

## Problemas que resolve

- Como posso escrever um código onde as classes instanciadas possam variar dentro de uma mesma interface?
- Como deixar o meu código desacoplado das classes concretas?

## Solução
- Extrair a lógica de criação de objetos para um método separado (o "método de fábrica").
- Invocar o factory method para receber uma instância qualquer que implemente a interface esperada.

## Quando usar

- Quando a classe não sabe de antemão que tipos de objetos precisa criar.
- Quando as subclasses são responsáveis por especificar os tipos de objetos a serem criados.
- Quando você quer fornecer uma interface para criar objetos em uma superclasse, mas permitir que subclasses alterem o 
  tipo de objetos que serão criados.

## Exemplo

Imagine um sistema de notificação que pode enviar notificações por diferentes canais, como email, SMS e push 
notification. Você pode usar o Factory Method para criar diferentes tipos de notificadores sem alterar o código do 
cliente.

```java
// Produto
interface Notificador {
    void enviar(String mensagem);
}

// Produtos Concretos
class NotificadorEmail implements Notificador {
    @Override
    public void enviar(String mensagem) {
        System.out.println("Enviando email: " + mensagem);
    }
}

class NotificadorSMS implements Notificador {
    @Override
    public void enviar(String mensagem) {
        System.out.println("Enviando SMS: " + mensagem);
    }
}

// Criador
abstract class NotificadorFactory {
    public abstract Notificador criarNotificador();
}

// Criadores Concretos
class EmailNotificadorFactory extends NotificadorFactory {
    @Override
    public Notificador criarNotificador() {
        return new NotificadorEmail();
    }
}

class SMSNotificadorFactory extends NotificadorFactory {
    @Override
    public Notificador criarNotificador() {
        return new NotificadorSMS();
    }
}

// Cliente
public class Main {
    public static void main(String[] args) {
        NotificadorFactory factory = new EmailNotificadorFactory();
        Notificador notificador = factory.criarNotificador();
        notificador.enviar("Olá, este é um teste de notificação!");
    }
}
```
```