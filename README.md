# ☕ Java Annotation Processor - Builder Pattern

<div align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21"/>
  <img src="https://img.shields.io/badge/Maven-3.11.0-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven"/>
  <img src="https://img.shields.io/badge/JavaPoet-1.13.0-005571?style=for-the-badge" alt="JavaPoet"/>
</div>
<br>

Este projeto é uma implementação completa de um **Annotation Processor** (Processador de Anotações) personalizado em Java. O objetivo principal é demonstrar como intercetar o processo de compilação do Java para gerar código dinamicamente, evitando *boilerplate* (código repetitivo).

O projeto implementa uma anotação customizada `@Builder` que, ao ser adicionada a uma classe de modelo, gera automaticamente uma classe no padrão de projeto **Builder** em tempo de compilação.

---

## 📸 Demonstração Visual

### 1. A Classe Original vs Código Gerado
> A classe `Person` recebe a anotação `@Builder`. Durante a compilação, o `PersonBuilder` é gerado automaticamente com todos os métodos *fluentes* prontos a usar.

<div align="center">
    <img width="1366" height="768" alt="javatrue" src="https://github.com/user-attachments/assets/72dc5172-80fd-427b-b037-2f6f7ecd6cf6" />
</div>

### 2. Configuração do Projeto
> O projeto original utilizava Gradle, mas foi totalmente **migrado e estruturado em Maven**, garantindo uma gestão de dependências mais robusta e nativa.

<div align="center">
<img width="1366" height="768" alt="Maven" src="https://github.com/user-attachments/assets/4655b0fd-3ce8-40d5-b691-5f725707b285" />
</div>

---

## 🏗️ Arquitetura Multi-Módulo

O projeto foi construído utilizando boas práticas de arquitetura de software, dividido em três módulos Maven independentes para separação de responsabilidades:

1. 📦 **`annotation`**: Contém estritamente a definição da anotação `@Builder`. É uma dependência extremamente leve que não polui o projeto final com lógicas de compilação.
2. ⚙️ **`processor`**: O "motor" do projeto. Contém o `BuilderProcessor` (que estende `AbstractProcessor`). Ele analisa as classes anotadas e escreve os novos ficheiros `.java`.
3. 🧪 **`sample`**: O módulo de aplicação e teste. É aqui que utilizamos a anotação na classe `Person` e testamos o resultado da geração através da classe `Main`.

---

## 🚀 Tecnologias e Bibliotecas

* **Java 21**: Utilização dos recursos mais recentes da linguagem.
* **Apache Maven**: Gestão de dependências e ciclo de vida de *build*.
* **Google AutoService (`1.1.1`)**: Biblioteca do Google que automatiza o registo do processador no ficheiro `META-INF/services/javax.annotation.processing.Processor`.
* **Square JavaPoet (`1.13.0`)**: API fluente da Square para gerar ficheiros `.java` dinamicamente de forma segura e legível.

---

## 🧠 Como Funciona "Por debaixo dos panos"?

1. O compilador do Java, ao ser executado pelo Maven, identifica o `maven-compiler-plugin`.
2. O plugin é instruído (via `<annotationProcessorPaths>`) a carregar o módulo `processor`.
3. O `BuilderProcessor` entra em ação, procurando todas as classes anotadas com `@Builder`.
4. Para cada classe, ele mapeia os atributos definidos (ex: `id` e `name`).
5. O `BuilderGenerator` utiliza o **JavaPoet** para escrever o ficheiro fonte final (ex: `PersonBuilder.java`) na pasta `target/generated-sources/annotations`.
6. O compilador Java retoma o trabalho e compila a nova classe gerada juntamente com o restante projeto.

---

## 💻 Como Executar na Sua Máquina

### Pré-requisitos
* Java Development Kit (JDK) 21 instalado.
* Apache Maven instalado.
* IDE (IntelliJ IDEA, Eclipse ou VS Code).

### Passo a Passo

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/Matheuskii/annotation-processor.git
   cd annotation-processor
    ```
Gere o código e compile o projeto:
Na raiz do projeto (onde está o pom.xml pai), execute o comando Maven:

Bash
```bash
mvn clean install
```

Neste momento, as classes Builder são geradas na pasta target.

Execute o código de teste:
Navegue até ao módulo sample, abra a classe br.com.dio.Main e execute o método main. A consola deverá imprimir a instância do objeto criado pelo Builder:

Plaintext
   Person{id=1, name='João'}
Execute o código de teste:
Navegue até ao módulo sample, abra a classe br.com.dio.Main e execute o método main. A consola deverá imprimir a instância do objeto criado pelo Builder:

