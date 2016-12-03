일단 MVC를 활용해서 만들지는 못했다.

public class Offer {

	private int years;
	private int semester;
	private String code;
	private String division;
	private String name;
	private int credit;
}

Offer라는 클래스를 만들어서 년도, 학기, 교과목코드, 구분, 교과명, 학점까지 입력하는 것이다.
생성자와 Getter함수와 Setter함수를 입력한다.

public Offer getOffer(String semester) {
		String sqlStatement = "select * from offers where semester=?";

		return jdbcTemplateObject.queryForObject(sqlStatement, new Object[] { semester }, new OfferMapper());

	}
DB에 저장된 내용을 불러와서 Offer에 객체로 저장한다.
이는 하나만일때는 queryForObject를 이용하고 다수는 query를 사용한다.

public boolean insert(Offer offer) {

		String code = offer.getCode();
		String division = offer.getDivision();
		String name = offer.getName();

		String sqlStatement = "insert into offers (code, division, name) value (?,?,?)";
		return (jdbcTemplateObject.update(sqlStatement, new Object[] { code, division, name }) == 1);
	}

새로운 DB를 집어넣는 함수이다.

public boolean update(Offer offer) {
		
		
		int years = offer.getYears();
		int semester = offer.getSemester();
		String code = offer.getCode();
		String division = offer.getDivision();
		String name = offer.getName();
		int credit = offer.getCredit();
		
		String sqlStatement = "update offers years=?, semester=?, code=?, division=?, name=?, credit=?";
		return (jdbcTemplateObject.update(sqlStatement, new Object[] { years, semester, code, division, name, credit }) == 1);
	}


DB에서 새롭게 업데이트를 할때에 사용하는 함수이다.


	<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource"
		destroy-method="close">
		<property name="driverClassName" value="${jdbc.driverClassName}" />
		<property name="url" value="${jdbc.url}" />
		<property name="username" value="${jdbc.username}" />
		<property name="password" value="${jdbc.password}" />
	</bean> 

DB에 있는 내용을 불러오기 위해서 꼭 만들어줘야하는 Bean이다.


jdbc.usename = root
jdbc.passwoed = admin
jdbc.driverClassName =com.mysql.jdbc.Driver
jdbc.url = jdbc:mysql://localhost:3306/phm

파일로 경로와 DB를 알려주는 것이다.
