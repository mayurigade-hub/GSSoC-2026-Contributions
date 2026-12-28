$data = Get-Content .\gssoc-prs.json -Raw | ConvertFrom-Json

$repoCount = ($data.repository.nameWithOwner | Sort-Object -Unique).Count

$readme = @"
# GSSoC'26 Contributions

A collection of my merged pull requests during GirlScript Summer of Code 2026.

## Contribution Overview

- **Merged Pull Requests:** $($data.Count)
- **Repositories:** $repoCount

## Contributions by Repository

"@

$groups = $data | Group-Object { $_.repository.nameWithOwner } | Sort-Object Name

foreach ($group in $groups) {
    $readme += "`n### $($group.Name)`n`n"

    foreach ($pr in ($group.Group | Sort-Object createdAt -Descending)) {
        $readme += "- [$($pr.title)]($($pr.url))`n"
    }
}

$readme | Set-Content .\README.md -Encoding utf8
