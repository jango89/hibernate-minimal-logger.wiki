```
@Component
public class HibernatePropsCustomizer implements HibernatePropertiesCustomizer {

    private final HibernateStatsProperties hibernateStatsProperties;

    public HibernatePropsCustomizer(HibernateStatsProperties hibernateStatsProperties) {
        this.hibernateStatsProperties = hibernateStatsProperties;
    }

    @Override
    public void customize(Map<String, Object> hibernateProperties) {
        //Hibernate logging configs
        System.getProperties().put("min.hibernate.stats.logging.updates.samples", hibernateStatsProperties.getUpdateSamples());
        System.getProperties().put("min.hibernate.stats.logging.deletes.samples", hibernateStatsProperties.getInsertSamples());
        System.getProperties().put("min.hibernate.stats.logging.inserts.samples", hibernateStatsProperties.getDeleteSamples());

        System.getProperties().put("min.hibernate.stats.logging.updates.enabled", hibernateStatsProperties.getNoOfRowsInMin());
        System.getProperties().put("min.hibernate.stats.logging.deletes.enabled", hibernateStatsProperties.getMinExecutionTimeInMillis());
        System.getProperties().put("min.hibernate.stats.logging.inserts.enabled", hibernateStatsProperties.isMetricPublishingEnabled());

        hibernateProperties.put("hibernate.integrator_provider", new ListenerIntegrator(hibernateProperties));
    }
}
```