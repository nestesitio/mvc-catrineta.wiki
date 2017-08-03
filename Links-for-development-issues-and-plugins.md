### How to Use PSR-4 Autoloading
https://experiencehq.net/articles/how-and-when-to-use-psr-4-autoloading-in-your-craft-plugins

1. Namespacing your classes.
2. Telling Composer where to find your classes.
3. Generating the Composer autoloader.
4. Using the Composer autoloader in your plugin.

### HTML5 Gantt
HTML5 Gantt chart control that lets you display a timeline for a hierarchy of tasks and milestones. Task dependencies, drag and drop support, inline task creating, custom CSS themes. Sample PHP/JavaScript project available for download.
https://code.daypilot.org/93862/html5-gantt-chart

### Top 11 project management tools for 2016
https://opensource.com/business/16/3/top-project-management-tools-2016
MyCollab is a multi-purpose solution which features tools for customer relationship management, document management, and project management. In this case, let's look at MyCollab-Project.

### qdPM
http://qdpm.net/index.php
Free project management tool for small team
qdPM is a free web-based project management tool suitable for a small team working on multiple projects. It is fully configurable. You can easy manage Projects, Tasks and People. Customers interact using a Ticket System that is integrated into Task management.

class Twig
{
    /**
     * Calls autoloader for twig
     */
    function __construct()
    {
        Twig_Autoloader::register();
        
        $this->viewsFolder = $_SERVER['DOCUMENT_ROOT'] . '/Views/';
        $this->cacheFolder = $_SERVER['DOCUMENT_ROOT'] . '/Storage/cache/';
        
        if (!file_exists($this->viewsFolder)) {
            die("Views Folder not Found");
        }
        
        FolderUtils::CreateFolder($this->cacheFolder);
        
        
        $loader = new Twig_Loader_Filesystem($this->viewsFolder);
        $this->twig = new Twig_Environment($loader, array(
            //'cache' => $this->cacheFolder,
            'cache' => false,
            'debug' => true,
        ));
        
        $this->twig->addExtension(new Twig_Extension_Debug());
    }
}