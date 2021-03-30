# Intro

While we generally advise developers to use sumaform to create development infrastructure (Server, clients, etc), it is not a must and can be a bit difficult to understand at the beginning.

Here is how to get started developing without sumaform, just by manually creating your infrastructure. It's written in an informal tone because it was originally written in answer to a user in Gitter.

# How to manually set up your development infrastructure

1. Install Uyuni Server Stable (2021.02 as of now)
2. Fork all of the packages of Uyuni master into your own OBS project: 
`for I in ``osc ls systemsmanagement:Uyuni:Master``; do osc branch systemsmanagement:Uyuni:Master $I home:pagarcia:winuyuni`.
E. g. in my case that results in: https://build.opensuse.org/project/show/home:pagarcia:winyuni). 
3. Copy the projectconfig and meta from https://build.opensuse.org/project/show/systemsmanagement:Uyuni:Master to your fork's to make sure everything builds.
4. When the packages in your fork are built, ssh into the Uyuni Server and `zypper ar --enable --refresh` the repo of your fork.
5. Stop Uyuni: `spacewalk-service stop` on the Uyuni Server
6. Run `zypper dup --allow-vendor-change --allow-arch-change --allow-name-change --allow-downgrade` on the Uyuni Server.  Your Uyuni Server is now updated to your fork.
7. Run `rpm -qi susemanager-schema` and note the version. As of today, it says 4.2.9.
8. Run `ls -lah /etc/sysconfig/rhn/schema-upgrade`. Notice the `susemanager-schema-4.2.X-to-susemanager-schema-4.2.Y`directories. If 4.2.X > 4.2.9 (or whatever version of `susemanager-schema` is installed on your system), then you need to manually execute those migration scripts: `psql -U uyunidatabaseuser -d uyunidatabase < /etc/sysconfig/rhn/schema-upgrade/susemanager-schema-4.2.9-to-susemanager-schema-4.2.10/*`. You may need to run this for more than one directory. You only need to do this if you modified some SQL, or (in the future) if you are rebasing your code and someone else modified the database.
9. If operating system packages were also upgraded, reboot. If not, just start Uyuni Server: `spacewalk-service start`. It might take a while to the database migrations.

# How to manually set up your development environment

1. Fork the Uyuni source code (https://github.com/uyuni-project/uyuni/) into your own repo (e. .g in my case https://github.com/paususe/uyuni).
2.  Clone the Uyuni upstream repository: `git clone git@github.com:uyuni-project/uyuni.git`
3. Add your own fork as a remote: `git remote add paususe git@github.com:paususe/uyuni.git`
4. Follow the instructions in http://bosdonnat.fr/slides/openSUSEAsiaSummit19/ to develop. 

What I typically do is I always develop locally, submit code to OBS for packages to be created, and then `zypper dup --allow-vendor-change --allow-arch-change --allow-name-change --allow-downgrade` on the Uyuni Server. It's a bit slower (I need to wait for OBS to finish) than deploying code directly to the Uyuni Server via SSH but that way I am sure I am always updating all the packages that might have been affected by my changes.