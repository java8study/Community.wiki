## 트랜잭션

### 트랜잭션 매니저의 종류
DataSourceTransactionManager
Connection의 트랜잭션 API를 이용해서 트랜잭션을 관리해주는 트랜잭션 매니저

```
<bean id="memberDao" class="...MemberJdbcDao"> 
    <property name="dataSource" ref='dataSource' />  
</bean>

<bean id="transactionManager'’ class="org.springframework.jdbc.datasource.DataSourceTransactionManager"
    <propertiy name = "datasource" reg = "dataSource" />
</bean>
```

- JpaTransactionManager
- HibernateTransactionManager
- JmsTransactionManager, CciTransactionManager
- JtaTransactionManager

### 코드에 의한 트랜잭션 경계설정
````
public class MemberService {
 
        @Autowired
        private MemberDao memberDao;
        private TransactionTemplate transactionTemplate;
         
        @Autowired
         // 구제적인 트랜잭션 매니저의 종류에 상관없이 동일한 트랜잭션 경계설정 기능을 이요할 수 있다.
        public void init(PlatformTransactionManager transactionManager) {
            this.transactionTemplate = new TransactionTemplate(transactionManager);
        }
         
        public void addmembers(final List<Member> members) {
            this.transactionTemplate.execute(new TransactionCallback {
                public Object doInTransaction(TransactionStatus status) {
                    // 트랜잭션 안에서 동작하는 코드, 트랜잭션 매니저와 연결되어 있는 모든 DAO는 같은 트랜잭션에 참여한다.
                    for(Member m : members) {
                        memberDao.addMember(m);
                    }
                    // 정상적으로 작업을 마치고 리턴되면 트랜잭션은 커밋된다.
                    // 만약 이전에 시작한 트랜잭션에 참여했다면 해당 트랜잭션의 작업을 모두 마칠 때까지 커밋은 보류된다.
                    // 리턴되기 이전에 예외가 발생하면 트랜잭션은 롤백된다.
                    return null;
                }
            });
        }         
        ... 
}
````

### 선언적 트랜잭션 경계설정

- aop를 이용한 트랜잭션
```
<tx:advice id="txAdvice" transaction-manager="transactionManager"> 
    <tx:attributes>
        <tx:method name="*" /> 
    </tx:attributes>
</tx:advice>
```
```
<aop:pointcut id = "txPointcut" expression="execution(* *..MemberDao.*(..))" />
```
```
<aop:config>
    <aop:pointcut id = "txPointcut" expression="execution(* *..MemberDao.*(..))" />
    <aop:advisor advice-ref = "txAdvice" pointcut-ref="txPointcut" />
</aop:config>
```
포인트컷은 기본적으로 인터페이스에 적용된다.
- AOP의 동작원리인 JDK 다이나믹 프록시는 인터페이스를 이용해 프록시를 만들기 때문이다.
- 토비의 스프링 1권 참조

- @Transactional
- 클래스의 @Transactional은 인터페이스의 @Transactional 선언보다 우선한다.
- 클래스의 메소드 > 클래스 > 인터페이스의 메소드 > 인터페이스

### 트랜잭션 속성

#### propagation : 트랜잭션을 시작하거나 기존 트랜잭션에 참여하는 방법을 결정

```
REQUIRED : Default 속성, 미리 시작된 트랜잭션이 있으면 참여하고 없으면 새로 시작한다.
SUPPORTS : 이미 시작된 트랜잭션ㄴ이 있으면 참여하고 그렇지 않으면 트랜잭션 없이 진행하게 만든다.
MANDATORY : 미리 시작된 트랜잭션이 있으면 참여하고 그렇지 않으면 새로 시작하지만 예외를 발생시킨다.
REQUIRES_NEW : 항상 새로운 트랜잭션을 시작한다.
NOT_SUPPORTED : 트랜잭션을 사용하지 않게 한다. 이미 진행중인 트랜잭션이 있으면 보류시킨다.
NEVER 트랜잭션을 사용하지 않도록 강제한다.
````

#### 트랜잭션 격리수준 : isolation

```
DEFAULT : 사용하는 데이터 엑세스 기술 또는 DB 드라이버의 디폴트 설정을 따른다.
READ_UNCOMMITTED : 가장 낮은 격리수준
READ_COMMITTED : 가장 많이 사용되는 격리수준 다른 트랜잭션이 커밋하지 않은 정보는 읽을 수 없다.
REPEATABLE_READ : 하나의 트랜잭션이 읽은 로우를 다른 트랜잭션이 수정하는 것을 막아준다.
SERIALIZABLE : 가장 강력한 트랜잭션 격리수준. 트랜잭션을 순차적으로 진행시킨다.
```
#### 트랜잭션 제한시간 : timeout

```
값 : 초단위
```

#### 읽기전용 트랜잭션 : read-only, readOnly

```
트랜잭션을 읽기전용으로 설정할 수 있다. 성능을 최적화하기 위해 사용될 수도 있고, 특정 트랜잭션 작업 안에서 쓰기 작업이 일어나는 것을 의도적으로 방지하기 위해 사용
```

#### 트랜잭션 롤백 예외 : rollback-for, rollbackFor, rollbackForClassName
```
선언적 트랜잭션에서는 런타임 예외가 발생하면 롤백한다.
예외가 발생하지 않거나 체크 예외가 발생하면 커밋한다.
체크 예외지만 롤백 대상으로 삼아야 하는 것이 있을 때 사용된다.
<tx:method name = "get*" read-only="true" rollback-for="NoSuchMemberException" />
@Transactional(readOnly=true, rollbackFor=NoSuchMemberException.class)
```

#### 트랜잭션 커밋 예외 : no-rollback-for, noRollbackFor, noRollbackForClassName
```
롤백 대상인 런타임 예외를 트랜잭션 커밋 대상으로 지정해준다.
사용방법은 rollback-for와 동일하다.
```
ORM(Hibernate, JPA), 비ORM(ibatis, Mybatis, Jdbc) 연동
ORM에서 insert나 update를 할 경우 flush()를 이용해 바로 적용을 시킨다. (영속성 관리 때문에 비ORM에서 읽어올 수 없기 때문에)
소스가 지저분해지기 때문에 aop를 이용해 flush()를 호출해서 사용할 수 있다.

### JTATransactionManager
한 개 이상의 DB나 JMS 작업을 하나의 트랜잭션 안에서 동작하게 하려면 서버가 제공하는 트랜잭션 매니저를 JTA를 통해 사용해야 한다.

