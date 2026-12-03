# Azure Monitor Baseline Alerts (AMBA)

[![Average time to resolve an issue](http://isitmaintained.com/badge/resolution/Azure/azure-monitor-baseline-alerts.svg)](http://isitmaintained.com/project/Azure/azure-monitor-baseline-alerts "Average time to resolve an issue")
[![Percentage of issues still open](http://isitmaintained.com/badge/open/Azure/azure-monitor-baseline-alerts.svg)](http://isitmaintained.com/project/Azure/azure-monitor-baseline-alerts "Percentage of issues still open")
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/Azure/azure-monitor-baseline-alerts/badge)](https://scorecard.dev/viewer/?uri=github.com/Azure/azure-monitor-baseline-alerts)

> [!IMPORTANT]
> 
> **AMBA Project – Transition and Planned Archival**
>
> [Azure Monitor health models](https://aka.ms/ahm/docs) are now the recommended approach for monitoring the health of Azure environments. Rather than focusing on individual resource-level alerts, health models represent Azure resources and services as interconnected components, providing a contextual view of overall workload health.
>
> This is a natural evolution of the work started by the AMBA project. AMBA provided customers with a consistent, best-practice foundation for Azure alerting at scale, covering key metrics and recommended thresholds. Health Models build on this by connecting those signals to provide a broader view of workload health. The experience, insights and community feedback from AMBA continue to inform and shape the Azure Monitor health models approach.
>
> **As these capabilities become fully established within Microsoft's official guidance, the AMBA project will be archived.** Its legacy will live on through the principles, learnings and contributions that have helped shape the future of monitoring on Azure. The archived project will remain publicly accessible as a reference.
>

Welcome to the **Azure Monitor Baseline Alerts (AMBA)** repo!  The purpose of this site is to provide best practice guidance around key alerts metrics and their thresholds.

This sites is broken down into two main sections:
1. **Services:** This section provides guidance for individual Azure services.  For each service, there is a list of key alert metrics and the recommended thresholds.

2. **Patterns / Scenarios:** This section provides guidance for common patterns / scenarios (like Azure Landing Zones), as well as policy definition and initiatives for deploying the alerts in your environment.

> **_NOTE:_**  Please check out our the [AMBA GitHub Pages](https://azure.github.io/azure-monitor-baseline-alerts/welcome) site for more interactive access to the content in this repo.

## Why is configuring alerts important?
When deploying Azure resources, it is crucial to configure alerts to ensure the health, performance, and security of your resources. By setting up alerts, you can proactively monitor your resources and take timely actions to address any issues that may arise.

Here are the key reasons why configuring alerts is important:

1. **Early detection of issues**: Alerts enable you to identify potential problems or anomalies in your Azure resources at an early stage. By monitoring key metrics and logs, you can detect issues such as high CPU usage, low memory, network connectivity problems, or security breaches. This allows you to take immediate action and prevent any negative impact on your applications or services.

2. **Reduced downtime**: By configuring alerts, you can minimize downtime by being notified of critical events or failures in real-time. This allows you to quickly investigate and resolve issues before they escalate, ensuring the availability and reliability of your applications.

3. **Optimized resource utilization**: Alerts help you optimize resource utilization by providing insights into resource usage patterns and trends. By monitoring metrics such as CPU utilization, memory consumption, or storage capacity, you can identify opportunities for optimization and cost savings.

4. **Compliance and security**: Configuring alerts is essential for maintaining compliance with regulatory requirements and ensuring the security of your Azure resources. By monitoring security logs and detecting suspicious activities or unauthorized access attempts, you can take immediate action to mitigate potential risks and protect your data.

5. **Proactive capacity planning**: Alerts provide valuable information for capacity planning and scaling your resources. By monitoring resource utilization trends over time, you can identify patterns and forecast future resource requirements. This helps you avoid performance bottlenecks and ensure a smooth user experience.


## Contributing

This project welcomes contributions and suggestions.  Most contributions require you to agree to a
Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us
the rights to use your contribution. For details, visit [Contributor License Agreements](https://cla.opensource.microsoft.com).

For detailed contribution guidelines and developer setup instructions, see the [Contributor Guide](https://azure.github.io/azure-monitor-baseline-alerts/contributing/).

When you submit a pull request, a CLA bot will automatically determine whether you need to provide
a CLA and decorate the PR appropriately (e.g., status check, comment). Simply follow the instructions
provided by the bot. You will only need to do this once across all repos using our CLA.

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/).
For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or
contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

## Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft
trademarks or logos is subject to and must follow
[Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general).
Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship.
Any use of third-party trademarks or logos are subject to those third-party's policies.
