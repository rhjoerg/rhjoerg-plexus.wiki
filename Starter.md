## Usage

See the following sample:

Notes:
- add `@Named`
- implement `Runnable`

```java
@Named
public class MyApplication implements Runnable
{
  private final PlexusContainer container; // or something else to inject

  @Inject
  public MyApplication(PlexusContainer container)
  { this.container = container; }

  @Override
  public void run() { ... }

  public static void main(String[] args)
  {
    PlexusStarter.start(MyApplication.class);
  }
}
```

By default, all `@Named` or `@Component` annotated classes within the package or a subpackage of the given class are added to the Plexus container.

Use `@PlexusPackages` annotation on your application class to fine-tune the packages (and subpackages) to include. If this annotation is present (or meta-present), the default behaviour is disabled.
