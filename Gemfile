source "https://rubygems.org"

# Built by GitHub Actions (.github/workflows/jekyll.yml), so we use Jekyll directly
# instead of the github-pages gem, which is stuck on Jekyll 3.
gem "jekyll", "~> 4.4"

# Default theme for new Jekyll sites.
gem "minima", "~> 2.5"

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.18"
end

# No longer default gems in Ruby 3.4+/4.0, but required by Jekyll and Liquid.
gem "logger"
gem "bigdecimal"

# Windows and JRuby does not include zoneinfo files, so bundle the tzinfo-data gem
# and associated library.
platforms :windows, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.1", :platforms => [:windows]

# Lock `http_parser.rb` gem to `v0.6.x` on JRuby builds since newer versions of the gem
# do not have a Java counterpart.
gem "http_parser.rb", "~> 0.6.0", :platforms => [:jruby]
