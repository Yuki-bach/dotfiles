# Dependabot PR Analysis

Please analyze the Dependabot PR: $ARGUMENTS

Follow these steps to thoroughly investigate the PR and provide the final report in Japanese:

## 1. Retrieve PR Information
- Use `gh pr view $ARGUMENTS` to get the PR details
- Extract the dependency name, version changes (from → to), and PR description
- Check the PR status, reviews, and CI/CD results

## 2. Analyze Dependency Changes
- Identify what dependency is being updated, and the release date.
- Check if it's a major, minor, or patch version update
- Look for the changelog or release notes URL in the PR description
- If available, fetch and analyze the changelog to understand what changed

## 3. Check for Breaking Changes
- For major version updates, carefully check for breaking changes
- Look for migration guides or upgrade instructions
- Search for deprecated APIs or removed features
- Check if the update requires code changes

## 4. Identify Usage Locations
- Search the codebase for all files importing or using this dependency
- Use grep, ripgrep, or IDE search to find:
  - Direct imports/requires of the package
  - Configuration files referencing the package
  - Lock files showing sub-dependencies
- List all locations where the dependency is used

## 5. Analyze Impact Scope
- Analyze how the dependency is used in each location
- Check if any of the breaking changes affect your usage
- Identify which parts of the application might be impacted
- Consider both direct and indirect effects

## 6. Security Assessment
- Check if this update includes security fixes
- Look for CVE references or security advisories
- Evaluate the urgency of the update

## 7. Check Update History
- Review the last commit that updated this dependency using git log
- Check if there's a documented reason for the current version (commit message, comments)
- Determine if version pinning is necessary due to known issues or compatibility concerns
- If pinning is needed, recommend exact version notation and document the reason

## 8. Test Strategy
- Suggest specific tests to run before merging
- Identify critical functionality that needs manual testing
- Recommend additional automated tests if needed

## 9. Summary and Recommendations

## Output Format (必ず日本語で出力)
Structure your analysis as a clear report in Japanese with:

### 概要
- 1-2文でPRの要約を記載

### 詳細分析
1. **更新内容**
   - パッケージ名:
   - バージョン変更: X.X.X → Y.Y.Y
   - 更新タイプ: メジャー/マイナー/パッチ

2. **使用箇所**
   - ファイルパスと行番号を具体的に記載
   - 使用方法の概要

3. **破壊的変更**
   - 有無と詳細
   - 必要な対応

4. **セキュリティ**
   - セキュリティ修正の有無
   - CVE情報

### 推奨事項
- **安全性評価**: 🟢 安全 / 🟡 注意が必要 / 🔴 危険
- **マージ推奨**: はい/いいえ（理由付き）
- **必要なアクション**:
  - マージ前に必要な作業のリスト
- **リスク**:
  - 潜在的なリスクと軽減策
- **優先度**: 高/中/低（セキュリティと機能への影響に基づく）

### テスト計画
- 実行すべきテストのリスト
- 重点的に確認すべき機能

Remember to:
- Be specific about file paths and line numbers
- Quote relevant code snippets when necessary
- Provide actionable insights, not just observations
- Consider the project's specific context and requirements
- **Always output the final report in Japanese**
- Post the analysis as a markdown-formatted comment on the PR
