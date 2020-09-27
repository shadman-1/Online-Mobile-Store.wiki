# ****ApiGen :
ApiGen is the tool for creating professional API documentation from PHP source code similar to phpDocumentor/phpDoc. It has support for PHP 5.3 namespaces, packages, linking between documentation, cross referencing to PHP standard classes and general documentation, creation of highlighted source code and experimental support for PHP 5.4 traits.

Features:****
* ApiGen is using their own TokenReflection library is used to describe the source code. It is safe (documented source code does not get included and thus parsed) and simple (you do not need to include or autoload all libraries you use in your source code).
* Detailed documentation of classes, functions and constants.
* Highlighted source code.
* Support of namespaces and packages with subpackages.
* Experimental support of traits.
* A page with trees of classes, interfaces, traits and exceptions.
* A page with a list of deprecated elements.
* A page with Todo tasks.
* Link to download documentation as ZIP archive.
* Checkstyle report of poorly documented elements.
* Support for docblock templates.
* Support for @inheritdoc.
* Support for {@link}.
* Active links in @see and @uses tags.
* Documentation of used internal PHP classes.
* Links to the start line in the highlighted source code for every described element.
* List of direct and indirect known subclasses, implementers and users for every class/interface/trait/exception.
* Check for a new version.
* Google CSE support with suggest.
* Google Analytics support.
* Support for multiple/custom templates.
* Sitemap and opensearch support.
* Support for different charsets and line endings.
* Highly customizable with lots of configuration options.

ApiGen is the simplest, the easiest to use and the most modern api doc generator. It is all PHP 7.1 features ready easy to extend with own Finder, Annotation Subscriber or even Generator.
Download link - https://php-download.com/package/apigen/apigen


Install process:****
{
    "require": {
        "apigen/apigen": "dev-master",
        "roave/better-reflection": "dev-master#c87d856"
    }
}
composer require apigen/apigen --dev
composer update


Usage:****
Generate API docs by passing single source and destination options:
vendor/bin/apigen generate src --destination docs.

Or generate API docs for multiple directories:
vendor/bin/apigen generate src tests --destination docs.


Configuration:****
apigen.yml
parameters:
    visibility_levels: [public, protected] # array
    annotation_groups: [todo, deprecated] # array
    title: "ApiGen Docs" # string
    base_url: "http://apigen.org/api" # string
    overwrite: false # bool

Annotations:****
@see, @covers, @uses are for referencing to Class, Function, Property, Method etc. element.

In Code****
/**
 * @see SomeClass
 * @see SomeClass::$propety
 * @see SomeClass::someFunction()
 */

Documentation****
@see <a href="class-SomeClass.html">SomeClass</a>
@see <a href="class-SomeClass.html#$someProperty">SomeClass::$property</a>
@see <a href="class-SomeClass.html#_someFunction">SomeClass::someFunction()</a>


@link for a website url.

In Code****
/**
 * This is already mentioned on Wiki.
 * @link https://en.wikipedia.org/wiki/United_we_stand,_divided_we_fall Click to see a cool quote
 */

Documentation****
This is already mentioned on Wiki.
@link <a href="https://en.wikipedia.org/wiki/United_we_stand,_divided_we_fall">Click to see a cool quote</a>.




Doxygen# ****
Doxygen is the de facto standard tool for generating documentation from annotated C++ sources, but it also supports other popular programming languages such as C, Objective-C, C#, PHP, Java, Python, IDL (Corba, Microsoft, and UNO/OpenOffice flavors), Fortran, VHDL, Tcl, and to some extent D.


Usability:****
Doxygen can generate an on-line documentation browser (in HTML) and/or an off-line reference manual (in $\mbox{\LaTeX}$) from a set of documented source files. There is also support for generating output in RTF (MS-Word), PostScript, hyperlinked PDF, compressed HTML, and Unix man pages. The documentation is extracted directly from the sources, which makes it much easier to keep the documentation consistent with the source code.
You can configure doxygen to extract the code structure from undocumented source files. This is very useful to quickly find your way in large source distributions. It can also visualize the relations between the various elements by means of include dependency graphs, inheritance diagrams, and collaboration diagrams, which are all generated automatically. One can also use doxygen for creating normal documentation.
It is developed under Mac OS X and Linux, but is set-up to be highly portable. As a result, it runs on most other Unix flavors as well. Furthermore, executables for Windows are available.

Download link-  http://doxygen.nl/files/doxygen-1.8.20-setup.exe for windows.


Some annotations and commands****:
All commands in the documentation start with a backslash (\) or an at-sign (@). If one prefer one can replace all commands starting with a backslash below by their counterparts that start with an at-sign.
\addindex,\addtogroup,\anchor,\arg,\attention,\author,\authors,\brief,\bug, \file,\fn,\headerfile,\hidecallergraph,\hidecallgraph,\hiderefby,\hiderefs,\hideinitializer,\param\parblock,\showinitializer,\showrefby,\showrefs etc.

Example:****
\fn (function declaration)
It indicates that a comment block contains documentation for a function (either global or as a member of a class). This command is only needed if a comment block is not placed in front (or behind) the function declaration or definition.
If comment block is in front of the function declaration or definition this command can (and to avoid redundancy should) be omitted.
A full function declaration including arguments should be specified after the \fn command on a single line, since the argument ends at the end of the line.

In Code**** 
class Fn_Test
{
  public:
    const char *member(char,int) throw(std::out_of_range);
};
 
const char *Fn_Test::member(char c,int n) throw(std::out_of_range) {}
 
/*! \class Fn_Test
 * \brief Fn_Test class.
 *
 * Details about Fn_Test.
 */
 
/*! \fn const char *Fn_Test::member(char c,int n) 
 *  \brief A member function.
 *  \param c a character.
 *  \param n an integer.
 *  \exception std::out_of_range parameter is out of range.
 *  \return a character pointer.
 */

Documentation****
const char * Fn_Test::member(char c,int n )		
             throw (std::out_of_range)	
	
Parameters****
c a character.
n an integer.
Exceptions****
std::out_of_range	parameter is out of range.
Returns**** 
a character pointer.


Advantages of Doxygen:****
PHP is now done using its bolted-on object and class structure. Whether or not this feels bolted on in the language itself (and it does), it should feel natural in the documentation.
Doxygen accomplishes this with some great features:

1. When a class inherits from another class or interface, documentation is inherited too. No need to explain the same method twice, even if you did override a superclass method.
2. Classes can be navigated (in generated documentation) by their class hierarchy, by class members, by namespace, and alphabetically by name.
Methods are sorted into categories -- constructors/destructors, public, private, protected, static, and so on. Properties and constants are sorted thus, too.
3. It can generate graphical glass diagrams. I know, it's eye candy. But beautiful functional eye candy.