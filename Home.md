Welcome to the java-ui-factory-ext wiki!

h1. GridView
```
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