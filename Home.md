Welcome to the java-ui-factory-ext wiki!

# GridView
```
public class Person {
  private String mFirstName;
  private String mLastName;

  // provide getters & setters
}

@JFrameProperties(frameCloseOperation = FrameCloseOperation.EXIT, height = 600, width = 800, title = "GridViewSample")
@UiWindowPosition(WindowPosition.CENTER)
@UiLayout(BorderLayout.class)
public class GridViewSample extends JFrame {

	private static Logger LOGGER = LoggerFactory
			.getLogger(GridViewSample.class);

	@UiBorderLayoutConstraint(BorderLayoutConstraint.CENTER)
	private GridView<Person> gridView;

	void onGridView_init() {
		LOGGER.debug("mainGridView_init");
	}

	public static void main(final String[] args) {
		SwingFactory.create(GridViewSample.class).setVisible(true);
	}
}
```