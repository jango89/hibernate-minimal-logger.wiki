### bootstrap.yml
```
min-hibernate-stats:
  loggingEnabled: true
  metricPublishingEnabled: true
  noOfRowsInMin: 10
  minExecutionTimeInMillis: 250

```

### PropertiesFile.java
```
@ConfigurationProperties("min-hibernate-stats")
@Configuration
public class HibernateStatsProperties {

    private boolean loggingEnabled = true;
    private boolean metricPublishingEnabled = true;
    private Integer noOfRowsInMin = 10;
    private Integer minExecutionTimeInMillis = 250;

}
```

### SpringBootApplication.class 
```
@SpringBootApplication
public class App extends ResourceServerConfigurerAdapter {
   
  @Autowired
  private HibernateStatsProperties hibernateStatsProperties;
  

  @Autowired
  public void setInfoProperties(ConfigurableEnvironment env) {
    System.getProperties().put("min.hibernate.stats.query.logging.min.rows", hibernateStatsProperties.getNoOfRowsInMin());
    System.getProperties().put("min.hibernate.stats.query.logging.min.executionTime.millis", hibernateStatsProperties.getMinExecutionTimeInMillis());
    System.getProperties().put("min.hibernate.stats.metrics.publish", hibernateStatsProperties.isMetricPublishingEnabled());
    System.getProperties().put("min.hibernate.stats.logging.enabled", hibernateStatsProperties.isLoggingEnabled());
 
    System.getProperties().put("hibernate.stats.factory", new MinimalStatisticsFactory());
  }
}
```

## Note

Since the Internal object creation of hibernate only grabs the metadata from global properties and discards if you add it directly to the yml or property files.