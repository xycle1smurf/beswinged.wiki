Welcome to the beswinged wiki!

This tool should not be necessary but in our daily business as DevOps or SRE we see environments which do not accomodate to common toolsets in development or production data centers.

One key issue is that modern software in containerized runtimes, be it plain docker or sophisticated kubernetes clusters, is likely to log in JSON format.
Neither OpenShift not Rancher provide even basic support of presenting such logs in a way that allows easy analysis or fast reasoning why what is going wrong. 

Looking on JSON logs as source file as a human is even worse than inspecting 70s data center printouts for various reasons. Not limited but most important that extra infrastructure like OpenShift (great software!), ELK stack, Greylog is required to analyze problems. These tools are really great and I would encourage any operator of containerized software to choose one and operate it. 

But reality shows that some customers, colleagues, bosses chose to spare some cents and instead like to create headaches for us.

So "beswinged" to the rescue. Inspect the code, download source in your critical infrastructure and compile and package yourself. That's why this tool will not include third party components, because in recent months and years supply chain attacks introduces a lot of security issues. For that reason we stick to JDK only APIs to reduce CVE frequency and leave security scans to you - the user.

