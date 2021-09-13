# Installation 

## pygetpapers
To install pygetpapers run `pip install pygetpapers`

Check if pygetpapers is properly installed:
`pygetpapers --help`

### Adding pygetpapers to path
In ubuntu the binaries are installed in ~/.local/bin by default. We can add this directory to our system path, and run pygetpapers from our console. To add the binary to the system path, execute:
`export PATH="$HOME/.local/bin:$PATH"`

## ami3

### Dependencies
- JAVA 
`sudo apt install default-jre`

To check if the software is successfully installed, run
`java --version`

- Maven
`sudo apt install maven`

After Java and Maven is installed, we git clone the repository, and build it.

```
git clone https://github.com/petermr/ami3.git
cd ami3
mvn install -Dmaven.test.skip=true
```
To add ami to system path execute the following command:
`export PATH="$HOME/ami3/target/appassembler/bin:$PATH"`