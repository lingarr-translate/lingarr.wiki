# Docker Volume Mappings for Radarr, Sonarr, and Lingarr

This guide explains how to map your host folders to the Docker containers for Radarr, Sonarr, and Lingarr. 
We'll cover two common use cases: single root folder and multiple root folders.

## Folder Structure Diagram

The following diagram illustrates the folder structure and mappings for both use cases:
[![](https://mermaid.ink/img/pako:eNqFU9tymzAQ_RWN-goejDEXZSYzbYiTNJe2xnmp8IMCwmYCiJFELnX875WFb4FkwtPuOXtWq7NiBROWUojggpN6CWZhXAH1ieahBWJ42xQyrwsKpoxJMGFFSrmIYVu3-X7iKUkJ53OEENcRMAfm6VtJagEkewPXuKRpTuYHyQ2OWLWVCB11JYfaa2Cap-AWZ3lRinkXv8Mle8ppn_iFBeUfEb-xfAJiyZ6PqT_4Jq8W24mKNtTVU0zq-qhwqtGod6NI47P-NC1xrw49AmefX_f-Y4pWaW8zkZrz_V6O1_L9q7X86A979pkNYceGUKPnPRvONT7pd26Ji_c2TLoTHaiLDnXZX-fVV4_osmNdUhAhQpqBrR1CcvZI0bcsS-yRZSSsYHyXnXQk2wN2ktE4GWfOTtJmXcnOv73mwbczd6_R2Qk0YEl5SfJU_YOrTYcYyiUtaQyRCtWcj5ulrlUdaSSLXqsEIskbakDOmsUSoowUQmVNnRJJw5yo11Hu0ZpUEK3gC0SmYw9GYycYOp43sqyxNXQM-AqRO3B93_VtOwiGduDaztqA_xhTLYYDyws8z3Us1_Z9pdPt_mpuM8H6P-nLPjE?type=png)](https://mermaid.live/edit#pako:eNqFU9tymzAQ_RWN-goejDEXZSYzbYiTNJe2xnmp8IMCwmYCiJFELnX875WFb4FkwtPuOXtWq7NiBROWUojggpN6CWZhXAH1ieahBWJ42xQyrwsKpoxJMGFFSrmIYVu3-X7iKUkJ53OEENcRMAfm6VtJagEkewPXuKRpTuYHyQ2OWLWVCB11JYfaa2Cap-AWZ3lRinkXv8Mle8ppn_iFBeUfEb-xfAJiyZ6PqT_4Jq8W24mKNtTVU0zq-qhwqtGod6NI47P-NC1xrw49AmefX_f-Y4pWaW8zkZrz_V6O1_L9q7X86A979pkNYceGUKPnPRvONT7pd26Ji_c2TLoTHaiLDnXZX-fVV4_osmNdUhAhQpqBrR1CcvZI0bcsS-yRZSSsYHyXnXQk2wN2ktE4GWfOTtJmXcnOv73mwbczd6_R2Qk0YEl5SfJU_YOrTYcYyiUtaQyRCtWcj5ulrlUdaSSLXqsEIskbakDOmsUSoowUQmVNnRJJw5yo11Hu0ZpUEK3gC0SmYw9GYycYOp43sqyxNXQM-AqRO3B93_VtOwiGduDaztqA_xhTLYYDyws8z3Us1_Z9pdPt_mpuM8H6P-nLPjE)
## Use Case 1: Single Root Folder

In this scenario, you have separate root folders for movies and TV series.

### Radarr (Movies) and Sonarr (TV Series) mapping

If *Radarr* has the following `movies` mapping:

```yaml
volumes:
  - /path/to/movies:/app/media/movies
```

And *Sonarr* has the following `tv` mapping:
```yaml
volumes:
  - /path/to/tv:/app/media/tv
```

### Lingarr
Lingarr maps the `movies` folder to `movies` and the `tv` folder to `tv`, and uses Sonarr and Radarr to find its directories:

```yaml
volumes:
  - /path/to/movies:/app/media/movies
  - /path/to/tv:/app/media/tv
```

## Use Case 2: Multiple Root Folders

In this scenario, you have a single `media` volume containing multiple root folders for both movies and TV series.

### Radarr (Movies) and Sonarr (TV Series) mapping

If *Radarr* has the following `movies` mapping:

```yaml
volumes:
  - /path/to/media:/app/media/
```

And *Sonarr* has the following `tv` mapping:

```yaml
volumes:
  - /path/to/media:/app/media/
```

### Lingarr

Lingarr maps the entire `media` folder to both `movies` and `tv` 
and uses root folder mapping from Sonarr and Radarr to find its directories:

```yaml
volumes:
  - /path/to/media:/app/media
```

## Important Notes

1. The paths on the left side of the colon (`:`) represent the folders on your host machine.
2. The paths on the right side of the colon (`:`) represent the folders inside the Docker container.
3. In Use Case 1, specific folders (`movies` and `tv`) are mapped to their respective locations in each container.
4. In Use Case 2, the entire `media` folder is mapped to each container, allowing access to all subfolders.
5. Lingarr acts as an intermediary, providing a unified mapping of both movies and TV series in both use cases.
6. Adjust the paths as necessary to match your specific folder structure.

Remember to restart your Docker containers after making changes to the volume mappings in your docker-compose file.