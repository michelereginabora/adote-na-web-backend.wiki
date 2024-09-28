# Anotações Spring em Uso

## Menu

1. [@SpringBootApplication](#springbootapplication)
2. [@Configuration](#configuration)
3. [@EnableAutoConfiguration](#enableautoconfiguration)
4. [@ComponentScan](#componentscan)
5. [@Bean](#bean)
6. [@Service](#service)
7. [@Autowired](#autowired)
8. [@RestController](#restcontroller)
9. [@RequestMapping](#requestmapping)
10. [@PostMapping](#postmapping)
11. [@RequestBody](#requestbody)
12. [@ControllerAdvice](#controlleradvice)

---

## Detalhes das Anotações

### @SpringBootApplication
Anotação composta que combina @Configuration, @EnableAutoConfiguration e @ComponentScan.

### @Configuration
Indica que uma classe declara um ou mais métodos @Bean e pode ser processada pelo contêiner Spring para gerar definições de bean.

### @EnableAutoConfiguration
Permite que o Spring Boot configure automaticamente o aplicativo com base nas dependências do classpath.

### @ComponentScan
Configura a varredura de componentes para encontrar e registrar beans Spring no pacote da aplicação.

### @Bean
Indica que um método produz um bean que deve ser gerenciado pelo contêiner Spring.

### @Service
Marca uma classe como um componente de serviço no Spring, permitindo que seja gerenciada e injetada automaticamente.

### @Autowired
Usada para injeção de dependência automática. O Spring fornecerá automaticamente instâncias das dependências necessárias.

### @RestController
Combina @Controller e @ResponseBody. Indica que a classe é um controlador onde cada método retorna dados de domínio serializados (geralmente em JSON).

### @RequestMapping
Define o mapeamento entre requisições HTTP e métodos manipuladores em classes de controlador.

### @PostMapping
Especialização de @RequestMapping para requisições HTTP POST.

### @RequestBody
Indica que um parâmetro de método deve ser vinculado ao corpo da requisição HTTP.

### @ControllerAdvice
Permite manipular exceções globalmente para toda a aplicação, não apenas para um controlador específico.