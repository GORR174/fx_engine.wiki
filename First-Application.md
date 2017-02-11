To create your first application, you need to create your new java project, add fx_engine to project ([[Installing]]). Nextly you need create Main class (This class must extends [[GApplication]] class) and set URL to your FXML file with method GApp.app.setScene(URL url);

Example:

    public class Main extends GApplication {

        public static void main(String[] args) {
            Main main = new Main();

            main.config.width = 1280;
            main.config.height = 720;
            main.config.title = "Engine Tester";

            new App(main);
        }

        @Override
        public void onStart() throws Exception {
            GApp.app.setScene(Main.class.getResource("/fxml/sample.fxml")); //URL path to your FXML file
            System.out.println("Application started!");
        }
    }

Next you need to create new controller class, it must extends [[GController]] class and link it with your FXML file

Example:

    public class SampleController extends GController {

        @Override
        public void onShow() {
            System.out.println("Scene showed!");
        }

        public void onButtonClick(ActionEvent actionEvent) {
            System.out.println("Clicked!");
        }
    }

Congratulations, just now you created your first application using FX_Engine!