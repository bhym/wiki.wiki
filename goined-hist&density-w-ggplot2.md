```
#df is a one-column (continuous_var) df of observation

df <- data.frame(continuous_var = rnorm(500, mean = 30, sd = 20))
n_bin <- 20

max_hist_bin <- max(table(cut(df$continuous_var,
                      breaks = seq(min(df$continuous_var),
                        max(df$continuous_var),
                        by = n_bin
                      )
                    )))

max_density_y <- max(density(df$continuous_var)$y)

df %>%
  ggplot(aes(x = continuous_var, y = after_stat(count))) +
  geom_histogram(binwidth = n_bin, fill = "skyblue", color = "black") +
  geom_density(aes(y = after_stat(density) * max_hist_bin / max_density_y),
               color = "red", linewidth = 1) +
  scale_y_continuous(sec.axis = sec_axis(~ . * max_density_y / max_hist_bin,
                                         name = "density")) +
  labs(x = NULL, title = "Histogram & Density - 3")
```