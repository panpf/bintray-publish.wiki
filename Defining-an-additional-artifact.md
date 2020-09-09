Similar to defining a customer artifact you can define an additional artifact that will be published together with the standard artifacts.

```java
import com.github.panpf.bintray.publish.*

def fooJarPublish(String publicationName, Project project) {
    project.task(publicationName + 'FooJar', type: Jar) {
        classifier = 'foo'
        from sourceSets.main.output
    }
}

publish {
    ...
    dryRun = true

    publishing {
        publications {
            fooPublication(MavenPublication) {
                groupId project.publish.groupId
                artifactId project.publish.artifactId
                publishVersion project.publish.publishVersion

                Artifacts artifacts = new JavaArtifacts()
                (artifacts.all(it.name, project) + fooJarPublish(it.name, project)).each {
                    delegate.artifact it
                }
                from artifacts.from(project)
            }
        }
    }

    publications = ['fooPublication']
}
```