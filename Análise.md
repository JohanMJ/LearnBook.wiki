## Concepção

**1.1. Para quem é o sistema?**

O sistema é para pessoas que possuem interesse em aprimorar suas hard skills.

**1.2. Que problemas ele resolverá?**
Com esse sistema, será disponibilizado cursos de ferramentas de mercado de trabalho, fornecendo um conhecimento com uma metodologia prática e simples.

**1.3. Onde ele será utilizado?**
Inicialmente entende-se como um sistema online, fornecendo acesso a cursos por um período de 90 dias. Possivelmente pode-se elaborar encontros presenciais para configuração de ferramentas um um workbench, contudo não se relaciona diretamente com o sistema.

**1.4. Quando ele será utilizado?**
Pode-se utilizar para treinamos empresariais, treinamentos pessoais ou apenas para entusiastas. 

**1.5. Por que ele é necessário?**

Atualmente as novas tecnologias que são encontradas no mercado como: QliKView, Qlik Sense, SAP Business One, SAS, etc.. Não apresentam uma comunidade aberta ou um material de fácil acesso, portanto a principal ideia do LearnBook é trazer um material simples e prático dessas tecnologias.

**1.6. Como ele funcionará?**

A ideia inicial é que um possível aluno faça o cadastro no sistema, tenha acesso a um curso gratuito para experimento por determinado tempo. Após esse período, ele será notificado do bloqueio do material e receberá uma oferta do curso completo por determinado valor. 

Após a compra do Curso poderá realizar todas as atividades e assim o Certificado de conclusão será gerado. E caso o aluno gere o Certificado de conclusão e queira refazer as atividades não haverá bloqueio. A cada 30 dias o aluno receberá uma notificação do período restante dos cursos que adquiriu. 

## 2. Análise da Aplicação

**2.1. Quais são os Atores do sistema?**

Os atores do sistema são o ADM LearnBook que será responsável por atuar as respostas do sistema, o Aluno que consumirá o Sistema e o Professor que será responsável por disponibilizar Cursos.

**2.2. Quais são as fronteiras do sistema?**
Nenhuma.

**2.3. Quais são os Casos de Uso do sistema?**

![](http://i.imgur.com/MygYzHn.png)

**2.4. Quais são as relações entre os Atores e Casos de Uso? / 2.5. Quais são os fluxos principais e alternativos?**

1. DCU - Gerar Certificado
![](http://i.imgur.com/aFDpoCW.png)

2. DCU - Bloqueio de Curso
![](http://i.imgur.com/nkJpvns.png)

4. DCU - Adicionar Atividades
![](http://i.imgur.com/vZynkp5.png)

5. DCU - Notificar período restante do Curso
![](http://i.imgur.com/0DaTYmM.png)

6. DCU - Compra de um Curso
![](http://i.imgur.com/fwlfKVT.png)

7. DCU - Adicionar Curso
![](http://i.imgur.com/uqKKGEd.png)


## 3. Análise de Domínio

**3.1. Quais são as Classes que compõem o domínio da informação?**

![](http://i.imgur.com/rgZ8OJt.png)ributos dessas classes?

**3.2. Quais são os principais atributos dessas classes?**

Na classe Curso os principais atributos são o tempo Estimado e sua lista de atividades. Na classe de Atividade seu principal atributo é sua descrição. Na classe Compra seu principal atributo está relacionado com o status da Compra. 

**3.3. Quais são as associações entre essas classes?**

As associações onde um Usuário tem um Endereço, vários Cursos e Compras. Um Curso possui um conjunto de atividades e uma atividade tem apenas um Curso. Cada compra possui um ou vários Recibos ou Pagamentos. 

**3.4. Quais são as multiplicidades das associações**

U - E (1-N). U - C (N-N), U - C (1-N), C-A(1-N), C-R/P (1-N)

**3.5. Existem relações de herança entre essas classes?

Não.
