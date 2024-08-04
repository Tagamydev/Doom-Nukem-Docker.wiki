# Running X11/Minilibx Applications on Windows 10/11 Using Docker

## Introduction
At 42, we utilize a graphics library called Minilibx for several projects. Minilibx operates on X11, a native windowing system of Linux. Porting X11 programs to Windows can be challenging. To simplify this process, we can develop and run our programs within a stable environment such as a Docker container, and display the application using an X11 server like VcXsrv. This method avoids the complexities of porting X11-developed apps to Windows.

## Tools Required
1. **Docker** - Containerization platform ([Download here](https://docs.docker.com/desktop/))
2. **VcXsrv** - X11 windowing system for Windows ([Download here](https://sourceforge.net/projects/vcxsrv/))
3. **PuTTY** - SSH client for Windows ([Download here](https://www.putty.org/))

## Docker Setup
In the repository, you have the sources, but to summarize:

1. **Install SSH and X11**
2. **Configure SSH** for port connections and X11 forwarding
3. **Assign a user** with a password for connection purposes
4. **Redirect the ports** correctly

## VcXsrv Setup
1. **Install VcXsrv**
2. **Start a server**
3. Go to the logfile and copy the `DISPLAY` value

## PuTTY Setup
1. For the hostname, use `youruser@localhost` and for the port, use the port you opened in SSH
2. Open SSH preferences and navigate to the `X11` tab
3. Enable `X11 forwarding` and in the `X display location`, enter the value you copied earlier
4. Start PuTTY, and you are all set.

You can now run X11 applications on Windows through Docker.

By following these steps, you can run X11/Minilibx applications seamlessly on Windows without the need for complicated porting processes.

## References

- [Docker Documentation](https://docs.docker.com/)
- [VcXsrv](https://sourceforge.net/projects/vcxsrv/)
- [PuTTY](https://www.putty.org/)
- [X11 Windowing System](https://www.x.org/wiki/)
- [SSH Configuration for X11 Forwarding](https://gist.github.com/vietlq/8b20d09fdfe5f02f8b511c7847df39ee)
- [SSH Configuration for X11 Forwarding with Xming](https://labs.eif.urjc.es/index.php/tutoriales/redirigir-la-salida-grafica-de-una-aplicacion-x11-a-nuestro-pc-windows/)
- [How to SSH into Docker containers](https://circleci.com/blog/ssh-into-docker-container/)
- [Linux x11 connection Docker](https://medium.com/@paliwalsamriddhi/gui-apps-within-a-docker-container-971681838fda)
