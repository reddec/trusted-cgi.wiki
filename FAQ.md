### Does trusted-cgi only run a single function at a time on the server?

Within one instance lambdas will be invoked strictly one by one (ie one lock per lambda).
This could be changed in the future, please, do not rely on it unless if it will not be mentioned explicitly in the documentation.

Source https://github.com/reddec/trusted-cgi/issues/1