```
@Configuration
class EhCacheConfig {
    @Bean
    fun ehCacheManagerFactoryBean(): JCacheManagerFactoryBean {
        val jCacheManagerFactoryBean = JCacheManagerFactoryBean()
        jCacheManagerFactoryBean.setCacheManagerUri(ClassPathResource("ehcache.xml").uri)
        return jCacheManagerFactoryBean
    }

    @Bean
    fun ehCacheManager(): CacheManager? {
        val jCacheCacheManager = JCacheCacheManager()
        jCacheCacheManager.cacheManager = ehCacheManagerFactoryBean().getObject()
        return jCacheCacheManager
    }
}
```kotlin