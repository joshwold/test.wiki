INTRO BLURB

Free security for your open source libraries


URL FOR OAUTH INSTALLATION

Waiting on dev


PAGE CONTENT

At no cost, SourceClear discovers which open source libraries are in use, all dependencies, where they came from, how they are licensed and most importantly, if they have any vulnerabilities.  We then equip your team with the required fix information for each.

Our vulnerability data ensures that you’ll find better targeted vulnerabilities because we continually scan millions of open source libraries for vulnerabilities not always disclosed in public vulnerability databases.

## Security connected to your code or builds

#### Automated scanning via integrations with Github or your build tools

![Connect to github](https://github.com/joshwold/test/blob/master/github_installation.jpg)

Automate security scanning by connecting SourceClear to your repos (such as Github) or to your build tools such as Maven, Gradle, Jenkins and Travis CI.  Scans can also be run on-demand via CLI.  Your source code never leaves your network, and results are always encrypted.

Completing your first scan is a two step process:

1) Install via CLI

    curl -sS https://download.srcclr.com/scm/install | bash

2) Scan your repo

    srcclr scan --upload --url https://github.com/githubname/repo


## Analyze your libraries

#### Discover everything possible about the libraries in your code

![Open source library analysis](https://github.com/joshwold/test/blob/master/security_dashboard.jpg)

Run your automated or on-demand analysis against repos, branches, tags or any combination to discover:

* which libraries are in use
* all dependencies
* where they came from
* if there are newer versions
* how they are licensed
* any vulnerabilities 


## Eliminate vulnerabilities

#### Spend your time fixing the issues that matter using method level analysis

![Eliminate security vulnerabilities](https://github.com/joshwold/test/blob/master/eliminate_vulneraiblities.jpg)

A library might be vulnerable, but you may not be exposed. Our method-level analysis helps you focus on issues that actually matter.

Get concise, actionable guidance including technical tear-downs, validation code and test scripts.  And finally you can make the fixes part of your workflow through our issue tracker integration.


## Far more than public vulnerability databases

#### We track millions of libraries to find all digital traces of vulnerabilities

Public vulnerability databases contain a small fraction of the vulnerabilities that exist in world’s open-source libraries.  Relying solely on public databases exposes you to real risks.

To build the most comprehensive vulnerability data possible, we supplement public databases with data we extract from the millions of projects that we sync, track and analyze.  Using some nifty data science on code analysis, code commits, issues, logs and more we compile the world’s most comprehensive database  of open source vulnerabilities.  


