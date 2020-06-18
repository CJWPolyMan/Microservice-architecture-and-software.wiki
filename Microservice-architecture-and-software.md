Welcome to the Microservice-architecture-and-software wiki!
# 摘要
随着云计算、物联网等技术迅速发展，用户对软件系统的需求趋于多样化，面向服务的体系架构（Service-oriented architecture，SOA）需要在服务稳定集成与需求灵活适配之间寻求平衡．基于这种情况，拥有独立进程、具备独立部署能力的微服务技术应运而生，它具有分布式存储、高可用性、可伸缩性、运维智能化等优势，能够弥补传统 SOA 的缺陷。“微服务”概念一经提出，就以其轻量化、独立化、精准化的特征，得到了各行业领域的关注，并被广泛应用于各行各业。本文主要阐述微服务的发展进行综合叙述，包括其国内外发展历程、应用趋势和框架等。为微服务未来的发展提供参考价值。
# Abstract
With the rapid development of cloud computing, Internet of Things and other technologies, users' needs for software systems tend to diversify. Service-oriented architecture (SOA) needs to find a balance between stable integration of services and flexible adaptation of requirements. Based on this situation, microservices technology with independent processes and independent deployment capabilities came into being. It has the advantages of distributed storage, high availability, scalability, and intelligent operation and maintenance. It can make up for the shortcomings of traditional SOA. As soon as the concept of "microservices" was proposed, it attracted the attention of various industries due to its lightweight, independent, and precise characteristics, and was widely used in various industries. This article mainly elaborates the development of microservices for a comprehensive narrative, including its domestic and international development history, application trends and framework. Provide reference value for the future development of microservices.
# 微服务架构技术概况
## 微服务架构
按 Martin Fowler 和 James Lewis 的定义，微服务架构风格是通过实现一系列微小的服务的方式，开发一个独立应用系统的方法，每个服务运行在自己的进程内，通过轻量级的机制与其他服务通信，通常是 HTTP 资源 API 的方式。这些服务都是围绕业务能力来构建，通过全自动部署工具来实现独立部署。这些服务，其可以使用不同的编程语言和不同的数据存储技术，并保持最小化集中管理。[1]
## 微服务架构的优势
微服务架构的主要优点在于它可以使软件架构变得灵活，经过低耦拆分的微服务在开发、测试、部署、更新阶段都带来了极高的效率，业务的变更变得低成本和低风险。越是在规模庞大的软件项目中，微服务架构的优势越明显。从企业角度来看，由于微服务架构只与API 相关，它使得不同服务可以使用不同的语言和开发框架进行开发，极大地扩大了企业对人才招聘的限定范围。从工程实现的角度来看，微服务架构能将以往开发中的代码、对
象和模块的复用转变为服务复用，大大降低项目在开发过程的管理成本，这对于一些需要基于基础版的软件功能进行个性化开发场景是帮助巨大的。
在实际应用中，不同的微服务通常以Docker 作为独立容器部署[2,3]，Docker 容器可以共享一台主机的内核代码部分，相比独立的资源消耗较大的虚拟机而言更加小巧。同时它在进程级别是相互隔离的，使得微服务的代码执行可以完全独立，即便其中某些微服务因故障无法工作，也不影响其它微服务，从而使整个软件服务的健壮性得到提升。Docker 的这种恰到好处的“半隔离半虚拟化”特点为微服务的应用提供了强有力的支撑。
## 微服务架构的不足
微服务架构诚然也有它的短处。首先，微服务架构的设计并不是将所有操作都服务化、组建化，例如一些数据库层的底层操作是不推荐服务化的。架构设计者需要根据业务具体情况进行合理的划分。此外，微服务架构的目的是解决软件开发和迭代过程中的效率问题，由于将本应该在内部使用的服务性功能以API的方式暴露出来，使得软件平台的一次对外数据服务过程中，需要增加数次基于HTTP 协议的内部数据传输。虽然传输在内网完成，但相比内存中函数接口的调用慢了几个数量级。这对于后期服务用量增加时，软件平台服务器的设计和部署是一个不小的挑战。最后，由于API在内网的暴露，设计者还需要对关键微服务进行鉴权保护，以保证一些敏感服务不被滥用。[4]


## 微服务架构的发展
### 微服务发展的五个关键时间节点
1. “微服务”这个概念最早是在2011年5月威尼斯的一个软件架构会议上讨论并提出的，用于描述一些作为通用架构风格的设计原则。
2. 2012 年 3 月在波兰克拉科夫举行的33rd Degree Conference 大会上，Thoughtworks 首席咨询师 James Lewis 做了题为《Microservices - Java, the Unix Way》的演讲，这次演讲里 James 讨论了微服务的一些原则和特征，例如单一服务职责、康威定律、自动扩展等等。
3. “微服务架构”则是由 Fred George 在 2012 年的一次技术大会上所提出，在大会的演讲中他讲解了如何分拆服务以及如何利用 MQ 来进行服务间的解耦，这就是最早的微服务架构雏形。
4. 而后由 Martin Fowler 发扬光大并且在 2014 年发表了一篇著名的微服务文章，这篇文章深入全面的讲解了什么是微服务架构。随后，微服务架构逐渐成为一种非常流行的架构模式，一大批的技术框架和文章涌现出来，越来越多的公司借鉴和使用微服务架构相关的技术。
5. 2016 年 4 月，Lightbend 公司的创始人兼 CTO、Akka 的作者 Jonas Bonér，发布了一本小册子《响应式微服务架构》，讨论了基于响应式原理的微服务架构，以及如何将其用于构建可扩展，可应对故障的隔离服务，并与其他服务结合以形成一个紧密的整体。
![image](https://user-images.githubusercontent.com/55076133/83853347-bf2aef00-a747-11ea-8664-1ad6452cb0d6.png)


特别值得一提的是，在微服务架构发展的过程中，还有两位技术大牛的影响不可忽视：
1. Chris Richardson：《POJOS IN ACTION》与《微服务架构的设计模式》的作者，也是著名开源项目 cloudfoundry 和 eventuate 的创始人，他做了大量的微服务架构相关的方法和实践的探索。
2. Sam Newman，Martin Fowler 和 James Lewis 的 Thoughtworks 前同事，《Building Microservices》和《Monolith To Microservices》这两本的作者，前一本中文版叫《微服务设计》，同时也是 2014 年著名的推特论战《单体应用 vs 微服务应用》的主角之一。

### 微服务架构的发展趋势
软件架构的发展趋势，简单的说可以分为这几个阶段：
1. 单体架构：最简单的架构风格，所有的代码在一起，部署到单个进程，例如打包成一个 war 或者 jar。
2. 垂直架构：随着业务的发展，系统变得复杂，通过结构化思考，大家发现对于大规模协同开发，有效的控制手段就是对系统进行抽象和分层，例如场景的 MVC 方式。
3. 面向服务架构（SOA）：面向服务架构从建设企业 IT 生态系统的角度思考架构问题，关注点是各个系统提供可以集成的业务服务能力，而且通常由 ESB 之类的集中化技术实现。
4. 微服务架构（MSA）：微服务架构风格，将系统设计为一组低耦合的微服务，每个服务独立的部署运行，服务间一般采用 REST 等方式通信，同时采用自动化的测试运维等技术降低服务拆分后的复杂度。

我们可以从 Google 的趋势图看到，从 2014 年起，微服务架构架构的热度就直线上升，成为最热门的技术之一。从国内的情况来看，一直到现在，每年的 QCon 大会都会有微服务架构版本，跟大家分享最新的微服务架构知识和实践经验。
![image](https://user-images.githubusercontent.com/55076133/83852261-1b8d0f00-a746-11ea-86dc-6ac85c0159c0.png)

# 微服务架构的发展和成长
目前微服务架构仅在一些中大型公司得到了实践，还没有完全被中小型企业接受。由于微服务架构的优势，给相关行业带来的将不止是软件开发管理上的影响。传统 IT 架构已无法应对爆炸式的业务增长，部分国内外企业已尝试采用先进的架构，改变信息系统构建方式，解决复杂的业务问题。国内的互联网企业：如阿里巴巴、京东，大型央企：如中石化、建设银行等已开展技术架构探索，并取得一定经验；国外，如沃尔玛、亚马逊等企业也已从新型架构中获益，微服务化架构体系已成为大型企业信息化转型的重要方向。[5]

## 对互联网信息化服务提供“助燃剂”
微服务架构的灵活性可以使项目的开发过程更易于管理，从而大幅度提升项目开发团队的开发效率。微服务独立性、分外分割的设计思想可以使开发人员更加关心组件内部的构造，从而提高软件代码的质量。同时，服务的复用使开发人员从以往的代码、对象、模块复用中解脱出来。服务复用的优势在于开发人员不需要在工程中去关心代码级别的构件和测试工作，仅需要依据定义好的 REST API 向相应地址发送请求即可，真正实现“一次部署无限使用”。这将使企业或项目团队在构建后续功能时，时间和人力成本大幅降低，从而整个行业将有更多时间基于已有微服务开发更多新的微服务，也可将一个项目过程中的某些微服务对外开放调用，获得收益。[5]

## 微服务商店的兴起
随着微服务开发者的增多，越来越多开发者愿意将自己开发的微服务开放给全网的用户使用，甚至已有开发者专门开发微服务为职业。SAP 公司于2016 年下半年推出了 Yaas 平台[6]，专门为微服务进行销售，Yaas 平台类似于手机端的应用商城、App Store，它是基于微服务架构实现的服务管理整台。Yaas 开放全世界的开发者接入他们自己开发的微服务应用并以服务调用次数作为计费依据，为开发者获取收益。目前Yaas 平台中已经集成了众多与电子商务相关的微服务, 如订单管理、支付管理、商品管理等。未来随着微服务开发者的增加，Yaas 平台的微服务应用将更加丰富。[5]

## 加速创业项目的成型
2014 年以来，随着国家创新创业政策的支持，越来越多的行业与互联网行业跨界融合，创业项目以井喷式涌现。通常创业项目中的信息服务平台开发和外包式的软件开发的过程有其极大的不同。创业项目中很多业务和商业模式都是试探性和实验性的，这导致其需求变化更为频繁。传统的统一式、整体式的服务开发框架难以适应，若创业团队不能把握好需求变更和生产环境的节奏，很容易造成服务整体性不可用。微服务架构的出现使得初创项目的软件开发可以遵循由中心到外围，由重要到次要的微服务开发次序，降低因需求临时变动带来的对项目整体性的冲击，从而加速项目的成形。[5]

# 微服务架构与软件产品及范例
1. 张宸等人提出了基于微服务架构的图书馆机构知识库设计研究，他们针对现有的知识机构库进行了分析，发现其在一些方面的不足，于是采用并行处理的系统构架和分布式存储结合的模式，是大数据时代图书馆知识机构库构建的可行发展方向。分析了微服务、Mesos资源管理模式和Docker微容器技术的特点与技术优势，从知识机构库异构性数据集群仓储及服务平台的实际情况出发，构建基于微服务架构的图书馆知识机构库技术实现框架。[7]
2. 周丹等人提出了基于微服务架构的校车安全管理系统设计与应用。为了实现移动式监控校车的实时运行动态，提出一种基于微服务架构的数据采集技术、GIS集成技术、车内视频监控集成技术、移动应用APP技术的校车安全管理系统。该系统将校车管理的整体应用分解为多个服务，服务之间采用RPC或API方式进行通信和协同。[8]
3. 郭栋等人发现随着微服务、容器等理念和技术的不断深入，云计算环境下的软件形态将进一步朝着云件（Cloudware）的方向发展。云件技术以服务为核心，以云平台为支撑，是实现传统软件云化的重要手段，是未来云环境下的软件开发、软件部署、软件运维和软件使用的重要手段，是软件在云计算平台下的新思想。文章基于轻量级容器技术和微服务架构，提出了一种新的云件 PaaS 平台，该平台可以在不修改传统软件的情况下，直接将软件部署到云端运行，并通过浏览器服务于终端用户。通过采用微服务架构设计，使得该云件平台具有较好的扩展性、规模化部署、容灾和灵活配置等特性。[2]
4. 张明森等人认为广告业务往往是大多数互联网公司的收入来源，是大多数互联网公司不可或缺的核心业务。广告系统包含两个重要组成部分：广告投放系统和广告检索系统。然而，随着企业广告业务规模的快速增长，广告系统也变得越来越庞大和笨重。为此，我们引入基于Spring Cloud的微服务架构，对系统重新进行架构设计和服务的拆分，并使用Docker部署各个子服务，实现了系统的轻量化，便于系统弹性扩展。传统企业实现广告系统时采用单体架构，即两个模块耦合在一个JVM进程里。在项目初期，单体应用较容易部署和测试。然而，随着项目需求的不断增加，单体应用由于各模块过于耦合会出现复杂性高、可靠性差、部署频率低下、扩展能力有限等缺点。本文提出将微服务架构应用于广告系统中以解决系统后期维护、扩展、优化等问题，研究如何划分各个微服务，并实现微服务在Docker容器下的部署。[9]
5. Masayuki Higashino等人移动代理是一个自主的软件模块，可以通过计算机网络在不同的计算机之间迁移。移动代理的范式和行为是像人类一样设计的，其社会如人与人之间的合作和竞争。移动代理的这个特性被认为有助于微服务的管理，因为微服务很难将这些生命周期和它们之间的关系作为一个分布式动态软件模块来管理。微服务体系结构的问题领域与移动代理技术部分重叠。所以他们讨论了移动代理技术在微服务体系结构中的应用，并给出了设计一个基于web的移动代理框架来管理微服务的需求。[10]
6. Yixue Zhao等人调查过去的十年中出现了大量分析和优化移动应用的技术。然而，这些技术组件在原始工具之外很难提取和重用。于是他们介绍了MAOMAO，一个用于重用和集成这些组件的基于微服务的参考体系结构。MAOMAO的两个目标是:(1)在实践中采用现有的app优化技术，(2)改进新技术的构建和评价。[11]

# 微服务架构开发框架概述
## SpringCloud架构
Spring Cloud[12]是一系列框架的有序集合。它利用Spring Boot的开发便利性巧妙地简化了分布式系统基础设施的开发，如服务发现注册、配置中心、消息总线、负载均衡、断路器、数据监控等，都可以用Spring Boot的开发风格做到一键启动和部署。Spring只是将目前各家公司开发的比较成熟、经得起实际考验的服务框架组合起来，通过Spring Boot风格进行再封装屏蔽掉了复杂的配置和实现原理，最终给开发者留出了一套简单易懂、易部署和易维护的分布式系统开发工具包。
Spring Cloud正是对Netflix的多个开源组件进一步的封装而成，同时又实现了和云端平台，和Spring Boot[13]开发框架很好的集成。
Spring Cloud是一个相对比较新的微服务框架[14]，2016年才推出1.0的release版本. 虽然Spring Cloud时间最短, 但是相比Dubbo等RPC框架, Spring Cloud提供的全套的分布式系统解决方案。
Spring Cloud 为开发者提供了在分布式系统[]15]（配置管理，服务发现[16]，熔断，路由，微代理，控制总线，一次性token，全居琐，leader选举，分布式session，集群状态）中快速构建的工具，使用Spring Cloud的开发者可以快速的启动服务或构建应用、同时能够快速和云平台资源进行对接。
![image](https://user-images.githubusercontent.com/55076133/83852895-1086ae80-a747-11ea-82dd-8eaccd39aa92.png)

从上图可以看出Spring Cloud各个组件相互配合，合作支持了一套完整的微服务架构。
1、其中Eureka负责服务的注册与发现，很好将各服务连接起来
2、Hystrix 负责监控服务之间的调用情况，连续多次失败进行熔断保护。
3、Hystrix dashboard,Turbine 负责监控 Hystrix的熔断情况，并给予图形化的展示
4、Spring Cloud Config 提供了统一的配置中心服务
5、当配置文件发生变化的时候，Spring Cloud Bus 负责通知各服务去获取最新的配置信息
6、所有对外的请求和服务，我们都通过Zuul来进行转发，起到API网关的作用
7、最后我们使用Sleuth+Zipkin将所有的请求数据记录下来，方便我们进行后续分析

Spring Cloud从设计之初就考虑了绝大多数互联网公司架构演化所需的功能，如服务发现注册、配置中心、消息总线、负载均衡、断路器、数据监控等。这些功能都是以插拔的形式提供出来，方便我们系统架构演进的过程中，可以合理的选择需要的组件进行集成，从而在架构演进的过程中会更加平滑、顺利。但是Spring Cloud 也有一个缺点，只能使用Java开发,不适合小型独立的项目。

## 腾讯开源微服务架构 Tars，高性能 RPC 开发框架
Tars是支持多语言的高性能 RPC 开发框架和配套一体化的服务治理平台，可以帮助企业或者用户以微服务的方式快速构建稳定可靠的分布式应用。
### 设计思想
Tars 的设计思路是采用微服务的思想对服务进行治理，同时对整个系统的各个模块进行抽象分层，将各个层次之间相互解耦或者松耦合，如下图：
![image](https://user-images.githubusercontent.com/55076133/83869242-e0e3a080-a75e-11ea-985e-94c84aaf4ca4.png)


### 平台特性
1、tars 协议：tars协议采用接口描述语言（Interface description language，缩写IDL）来实现，它是一种二进制、可扩展、代码自动生成、支持多平台的协议，使得在不同平台上运行的对象和用不同语言编写的程序可以用PRC远程调用的方式相互通信交流， 主要应用在后台服务之间的网络传输协议，以及对象的序列化和反序列化等方面。
2、调用方式：通过IDL语言协议，可以定义服务提供的接口，并自动生成客户端和服务端的相关通信代码，服务端只需实现业务逻辑即可对外提供服务，客户端通过自动生成的代码即可调用服务，调用方式支持三种模式：同步调用：客户端发出调用请求后等待服务返回结果后再继续逻辑；异步调用：客户端发出调用请求后继续其他业务逻辑，服务端返回结果又由回调处理类处理结果；单向调用：客户端发出调用请求后就结束调用，服务端不返回调用结果。
3、负载均衡：框架通过名字服务来实现服务的注册与发现，Client通过访问名字服务获取到被调服务的地址信息列表，Client再根据需要选择合适的负载均衡方式来调用服务，负载均衡支持轮询、hash、权重等多种方式。
4、容错保护：容错保护通过两种方式实现：名字服务排除和Client主动屏蔽。
5、过载保护：为了防止业务因为访问量突增或服务器故障造成系统整体的繁忙，进而导致全部服务的不可用，框架内部做相应设计来应对。实现请求队列，服务调用通过非阻塞方式实现异步系统，从而达到提升系统处理能力的目的。并且对队列的长度进行监控，当超过某个阀值，则拒绝新的请求。对请求设置超时时间，当请求包从队列里读取出来是判断请求是否超时，如果超时则不做处理。
6、集中配置：对业务配置进行集中管理并且操作web化，使配置修改更容易，通知更及时，配置变更也更安全；对配置变更进行历史记录，让配置可以轻松回退到前一版本。配置拉取服务化，服务只需调用配置服务的接口即可获取到配置文件。
其整体架构如下所示：
![image](https://user-images.githubusercontent.com/55076133/83852759-dd441f80-a746-11ea-9726-82becaf819cb.png)

# 参考文献
[1]  Martin Fowler.Microservices[M],2014.<br>
[2]  郭栋, 王伟, 曾国荪. 一种基于微服务架构的新型云件 PaaS 平台[J],信息网络安全,2015(11):15-20.<br>
[3]  孙海洪. 微服务架构和容器技术应用[J],金融电子化, 2016(5):63-64. <br>
[4] Tasneem Salah, M. Jamal Zemerly, Chan Yeob Yeun, et al. The evolution of distributed systems towards microservices 
    architecture[C],Proceedings of 2016 11th International Conference for Internet Technology and Secured Transactions 
    (ICITST),2016. <br>
[5] 李贞昊. 微服务架构的发展与影响分析[J],信息系统工程,2017(01):154-155.<br>
[6] 孙杰贤. 从YaaS看传统软件企业转型[J], 中国信息化, 2016(8):60-61.<br>
[7] 张宸,王惠森. 基于微服务架构的图书馆机构知识库设计研究[J].图书馆学研究,2017(08):59-63+97.<br>
[8] 周丹,雷晓玲,章民融. 基于微服务架构的校车安全管理系统设计与应用[J].计算机应用与软件,2018,35(08):165-169.<br>
[9] 张明森,黄宏敏,詹瑞典.基于Spring Cloud微服务架构的广告系统的设计与实现[J].电子世界,2020(08):165-166.<br>
[10] Masayuki Higashino. Application of mobile agent technology to microservice architecture[C], Proceedings of the 19th International Conference on Information Integration and Web-based Applications & Services,2017,pp:526–529.<br>
[11] Yixue Zhao,Nenad Medvidovic. A Microservice Architecture for Online Mobile App Optimization[C], Proceedings of the 2019 IEEE/ACM 6th International Conference on Mobile Software Engineering and Systems (MOBILESoft),2019.<br>
[12] 吴旭君. 基于Spring Cloud微服务架构的数据服务系统的实践[J],计算机产品与流通,2020(03):93.<br>
[13] 文娟,王加胜. 基于Vue和Spring Boot的校园记录管理Web App的设计与实现[J].计算机应用与软件,2020,37(04):25-30+88.<br>
[14] Álvaro Brandón,Marc Solé,Alberto Huélamo,et al. Graph-based root cause analysis for service-oriented and microservice architectures[J], Journal of Systems and Software, 2019,(159).<br>
[15] Author M.Al-Sayed,Hesham A.Hassan, bFatma A.Omara. An intelligent cloud service discovery framework[J],Future Generation Computer Systems,2020,(106).<br>
[16] Jonathan Mace,Ryan Roelke,Rodrigo Fonseca. Pivot tracing: dynamic causal monitoring for distributed systems[J], Communications of the ACM, 2020,63(03).<br>



# 作者列表
1、陈骏武负责制作Markdown文件和查找文献 Github账号：cjwnuzx@qq.com<br>
2、宣靖雯负责制作PPT和查找文献          Github账号：
# 演讲PPT