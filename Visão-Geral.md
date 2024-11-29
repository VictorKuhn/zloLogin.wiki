# Visão Geral do ZLO Login - Microserviço de Autenticação

## O Papel do ZLO Login

O **ZLO Login** é um microserviço de autenticação altamente especializado, desenvolvido para atender à plataforma ZLO, cujo objetivo é conectar pessoas em situações de dependência a cuidadores de forma eficiente, segura e escalável. Este microserviço é a base de todo o sistema de segurança da plataforma, sendo responsável por validar acessos, gerenciar permissões e garantir a confidencialidade das informações dos usuários.

O projeto foi concebido para operar de forma independente dos demais módulos, garantindo que problemas em outros serviços não afetem a autenticação. Essa arquitetura descentralizada reflete princípios modernos de design de software, como alta coesão, baixo acoplamento e separação de responsabilidades, essenciais para sistemas distribuídos em larga escala.

---

## Por Que Escolhemos Microserviços?

A decisão de adotar uma arquitetura baseada em microserviços foi motivada pelos seguintes fatores técnicos e estratégicos:

1. **Independência Operacional**: 
   - Cada módulo da plataforma ZLO pode evoluir, ser escalado ou até mesmo reimplantado sem impactar o funcionamento do ZLO Login.
   - Caso outros serviços estejam inativos ou em manutenção, o ZLO Login permanece funcional, garantindo que os usuários possam se autenticar e acessar recursos disponíveis.

2. **Escalabilidade Horizontal**: 
   - O ZLO Login pode ser escalado separadamente para lidar com picos de demanda, por exemplo, durante horários de alta utilização.
   - A implementação no AWS Elastic Beanstalk permite o ajuste automático de recursos de acordo com o tráfego, assegurando alta disponibilidade.

3. **Segurança Avançada**:
   - A independência do microserviço isola as operações de autenticação, reduzindo os vetores de ataque e protegendo dados sensíveis de acessos não autorizados.

4. **Flexibilidade e Manutenção**:
   - Alterações ou melhorias podem ser feitas no ZLO Login sem necessidade de alterar outros módulos.
   - A modularidade do sistema facilita a identificação e correção de problemas, bem como a incorporação de novas funcionalidades.

---

## Tipos de Usuários e Autenticação

O ZLO Login foi projetado para atender dois tipos principais de usuários, cada um com fluxos de autenticação distintos e funcionalidades específicas:

1. **Usuários Comuns**:
   - Incluem os perfis de **RESPONSÁVEL**, **CUIDADOR** e **ADMIN**.
   - Cada usuário possui credenciais exclusivas (e-mail e senha) e recebe um token JWT com permissões específicas baseadas no seu perfil. Este token é utilizado para acessar recursos restritos da plataforma.
   - A autenticação por tokens reduz a necessidade de sessões persistentes no backend, tornando o sistema mais escalável.

2. **Usuários Temporários**:
   - Projetados para cenários de uso rápido e objetivo, como auxiliar dependentes sem necessidade de cadastro completo.
   - A autenticação é realizada apenas com **e-mail** e **telefone**, gerando um token JWT com validade de 15 minutos.
   - Em caso de reutilização das mesmas credenciais antes do vencimento do token, a autenticação é renovada automaticamente, sem criar duplicidade de dados.
   - Após o vencimento do token, o sistema registra a tentativa de acesso com um identificador único, garantindo rastreabilidade para auditoria.

---

## Segurança e Confiabilidade

A segurança foi um dos pilares fundamentais na concepção do ZLO Login. Entre as práticas adotadas estão:

1. **Autenticação Baseada em JWT**:
   - Cada token JWT é assinado com uma chave secreta exclusiva, garantindo que as informações contidas nele sejam verificáveis e protegidas contra manipulações.
   - O token inclui dados como e-mail, ROLE do usuário e tempo de expiração, permitindo autenticações rápidas e seguras.

2. **Criptografia de Senhas**:
   - Todas as senhas são criptografadas com o algoritmo BCrypt antes de serem armazenadas no banco de dados, protegendo as credenciais mesmo em caso de vazamento de dados.

3. **Recuperação de Senha Segura**:
   - A recuperação de senhas utiliza tokens JWT temporários enviados por e-mail. Esses tokens possuem validade limitada, protegendo contra usos maliciosos.

4. **Auditoria e Rastreamento**:
   - O sistema registra todas as ações relevantes, como criação de usuários temporários, acessos e renovações de tokens. Esses registros são essenciais para rastreamento e conformidade com políticas de segurança.

5. **Infraestrutura Segura na AWS**:
   - O ZLO Login utiliza Security Groups, regras de inbound e outbound, além de configurações específicas de IAM (Identity and Access Management) para proteger as instâncias e o banco de dados.
   - O PostgreSQL no AWS RDS está configurado com acesso restrito e snapshots automáticos para recuperação de desastres.

---

## Escalabilidade

O ZLO Login foi projetado para escalar horizontalmente de acordo com o crescimento da plataforma ZLO. Isso foi alcançado com:

1. **Implantação na Nuvem**:
   - O uso do Elastic Beanstalk permite que novas instâncias sejam criadas automaticamente durante picos de tráfego, garantindo alta disponibilidade.

2. **Banco de Dados Otimizado**:
   - O PostgreSQL foi configurado para suportar operações intensivas, com índices otimizados para consultas frequentes relacionadas a autenticação.

3. **Desacoplamento**:
   - A independência do ZLO Login permite que ele seja escalado separadamente de outros módulos, reduzindo custos e aumentando a eficiência operacional.

---

## Benefícios para a Plataforma ZLO

1. **Alta Disponibilidade**:
   - Mesmo em cenários de falhas ou manutenção de outros serviços, o ZLO Login mantém o sistema de autenticação em funcionamento.

2. **Conformidade e Auditoria**:
   - A auditoria de acessos temporários e regulares garante conformidade com requisitos legais e internos de segurança.

3. **Melhor Experiência do Usuário**:
   - Autenticações rápidas e processos automatizados de renovação de tokens melhoram a experiência para usuários finais e cuidadores.

4. **Futuro-Proofing**:
   - A arquitetura modular permite que o ZLO Login seja facilmente integrado a novos módulos da plataforma ou adaptado a novas tecnologias.

---

## Conclusão

O ZLO Login vai além de um simples sistema de autenticação. Ele é o coração da segurança e escalabilidade da plataforma ZLO, garantindo que cada interação entre usuários e a aplicação seja protegida, confiável e eficiente. Com práticas de desenvolvimento modernas, foco em segurança e um design preparado para o crescimento, o ZLO Login posiciona a plataforma ZLO como uma solução robusta para seu público-alvo.